# Telecom MCP Servers, Gateway, and Simulators

MCP servers for a telecom NOC domain that includes alarms, trouble tickets, performance
jobs, network analytics, device location, authentication subscription data,
and read-only CLI access to real network devices. These are fronted by a single MCP
Gateway with JWT auth, backed by a mix of OpenAPI mock servers and one real
simulated network lab. This is the tool layer the
[SDG pipeline](https://github.com/ravisharma5/telco-tool-calling-sdg-pipeline)
generates its training data against.

## How it fits together

```
                         ┌─────────────────────────────┐
                         │   MCP Gateway (Istio/Envoy)  │
                         │   JWT auth via Keycloak,     │
                         │   Kuadrant AuthPolicy        │
                         └──────────────┬───────────────┘
                                        │ MCP Streamable HTTP
        ┌───────────────┬──────────────┼──────────────┬───────────────┐
        ▼               ▼              ▼              ▼               ▼
   mcp-tmf621      mcp-tmf628     mcp-tmf642      mcp-nwdaf        mcp-udr
  (trouble          (perf jobs/   (alarms)       (analytics)   (auth subscription
   tickets)       tracking recs)                                    data)
        │               │              │              │               │
        ▼               ▼              ▼              ▼               ▼
   Prism mock      Prism mock     Prism mock      NextGCore       NextGCore
  (OpenAPI spec)  (OpenAPI spec) (OpenAPI spec)   NWDAF NF       UDR NF

        mcp-camara / mcp-camara-device-status          mcp-telecom
       (location, roaming, reachability,          (real SSH/NETCONF/SNMP
            network type via CAMARA)                access to a live
                     │                             Nokia SR Linux lab,
                     ▼                              via Clabernetes)
                Prism mock
               (CAMARA spec)
```

Everything under `mcp/*/server.py` is a thin FastMCP wrapper generated (and
hand-finished) from a real OpenAPI/3GPP spec via `mcp/tooling/openapi_to_mcp.py`,
except `mcp-telecom`, which is its own standalone project; please see
[`mcp/mcp-telecom/README.md`](mcp/mcp-telecom/README.md) for that one, it has
its own install/usage story independent of this gateway.

## What's a mock and what's real

Worth knowing before you build anything on top of this: `backends/prism/`
serves canned OpenAPI examples for TMF628/642 and CAMARA — real spec
compliance, fake data, no state. TMF621 (trouble tickets) instead uses
`backends/tmf621-mock/`, a small stateful mock: a create returns a new
ticket ID, and later gets, lists and patches reflect it. Prism's static mode
returned the same example ticket for every call, which taught a model to
cite that one ID. The mock's state is in memory and resets on restart. `backends/openshift/nextgcore/` is an
actual build of [NextGCore](https://github.com/NextgCoreLab/nextgcore), a
real (if dev-profile) 5G core implementation, backing NWDAF and UDR — real
NF behavior, but a real core needs real UE/gNB traffic to generate anything
beyond infrastructure-level metrics, and this deployment doesn't have that
(more below). `mcp-telecom`'s three routers are the one place with no mock
at all: real Nokia SR Linux containers, in a real ring topology, running
real CLI commands over real SSH.

### TMF field names in tool schemas

TMF specs name fields `@type`, `@baseType`, `@schemaLocation` and
`@referredType`. LangChain-based MCP clients (including Langflow) silently
drop arguments whose names start with `@`, so the TMF MCP servers expose
them as `at_type`, `at_baseType`, and so on, and translate them back to the
`@` form before calling the backend. `patchTroubleTicket` takes the ticket
ID as plain `id`.

## Deploy order

Namespaces and CRDs first, then the backends, then the gateway, then the
MCP servers:

```bash
# 1. Namespaces
oc apply -f backends/openshift/namespace.yaml
oc apply -f gateway/openshift/namespace.yaml
oc apply -f mcp/openshift/namespace.yaml

# 2. Operators the gateway depends on (OpenShift Service Mesh, Kuadrant/
#    Authorino, cert-manager, Keycloak) -- subscribe and wait for Ready
#    before anything else, these take a few minutes each
oc apply -f gateway/openshift/ossm-subscription.yaml
oc apply -f gateway/openshift/istio-cni.yaml
oc apply -f gateway/openshift/istio.yaml
oc apply -f gateway/openshift/cert-manager-subscription.yaml
oc apply -f gateway/openshift/authorino-subscription.yaml
oc apply -f gateway/openshift/kuadrant.yaml
oc apply -f gateway/openshift/keycloak-subscription.yaml
oc apply -f gateway/openshift/keycloak.yaml
./gateway/openshift/configure-keycloak.sh

# 3. Backend mocks + NextGCore
oc apply -f backends/openshift/configmap-backend-routing.yaml
oc apply -f backends/openshift/   # Prism + tmf621-mock BuildConfigs and deployments
oc start-build tmf621-mock --from-dir=backends/ -n <your-namespace> --follow
oc apply -f backends/openshift/nextgcore/

# 4. MCP Gateway itself
oc apply -f gateway/openshift/mcp-gateway-subscription.yaml
oc apply -f gateway/openshift/gateway.yaml
oc apply -f gateway/openshift/auth-policy.yaml
oc apply -f gateway/openshift/reference-grant.yaml

# 5. Each MCP server, then its gateway wiring (HTTPRoute + MCPServer/
#    MCPVirtualServer CRs) -- repeat per domain
oc apply -f mcp/openshift/mcp-tmf621-deployment.yaml
oc apply -f gateway/openshift/httproute-tmf621.yaml
oc apply -f gateway/openshift/mcpsr-tmf621.yaml
# ...same pattern for tmf628, tmf642, nwdaf, udr, camara, camara-device-status
oc apply -f gateway/openshift/mcpvs-tmf.yaml
oc apply -f gateway/openshift/mcpvs-infra.yaml

# 6. mcp-telecom + its Nokia SR Linux lab (needs Clabernetes installed
#    separately -- see mcp/mcp-telecom/README.md and the comments in
#    clabernetes-topology-cr.yaml for the exact SCC grants it needs)
oc apply -f mcp/openshift/mcp-telecom-deployment.yaml
oc apply -f mcp/openshift/clabernetes-topology-cr.yaml
oc apply -f gateway/openshift/httproute-telecom.yaml
oc apply -f gateway/openshift/mcpsr-telecom.yaml
```

Every manifest here uses `<your-namespace>`/`<your-cluster-domain>`-style
placeholders instead of a real cluster's values — fill those in for your
own environment before applying.

## Running this on plain Kubernetes, not OpenShift

Everything here was built and tested against OpenShift, and a chunk of it is
genuinely OpenShift-specific. If you're standing this up on a bare
Kubernetes cluster (a single VM, kubeadm, k3s, whatever), here's what
changes:

I'm deliberately not handing you a block of `helm install` commands to copy
and run — operator install commands change chart repos, release names, and
flags often enough that a command I don't verify live has a real chance of
being subtly wrong in a way that's more confusing than no command at all.
What follows is grounded in what this repo's own manifests actually pin, not
guessed, with an explicit note wherever I can't vouch for the exact command.

**Gateway API CRDs** — OpenShift ships these bundled with OSSM; plain k8s
doesn't have them by default. Install the standard channel before anything
else here:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/latest/download/standard-install.yaml
```

**Swap these for their upstream equivalent** — same open-source project,
different install mechanism:

- `ossm-subscription.yaml`, `istio.yaml`, `istio-cni.yaml` install OpenShift
  Service Mesh (Red Hat's Istio distribution, via the Sail Operator). On
  plain k8s, install upstream Istio with the `GatewayAPI` support enabled:

  ```bash
  istioctl install --set profile=minimal -y
  ```

  That's Istio's own standard quickstart command, not something specific to
  this project — check `istioctl x precheck` first and confirm whatever
  Istio version you install supports `gatewayClassName: istio` directly
  (current releases do).

- `cert-manager-subscription.yaml` installs Red Hat's cert-manager operator
  build. The version actually pinned here is **cert-manager v1.20.1** (see
  that file's own comment) — install the same upstream version so you're
  not debugging a version-skew problem that has nothing to do with this
  project:

  ```bash
  helm repo add jetstack https://charts.jetstack.io --force-update
  helm install cert-manager jetstack/cert-manager \
    --namespace cert-manager --create-namespace \
    --version v1.20.1 --set crds.enabled=true
  ```

- `authorino-subscription.yaml` and `rhcl-deps-subscription.yaml`
  (`dns-operator`, `limitador-operator`, `rhcl-operator`) are Red Hat's
  packaging of upstream Kuadrant components — `rhcl-operator` specifically
  is Red Hat's build of the open-source `kuadrant-operator`, which bundles
  Authorino and Limitador itself. Kuadrant publishes its own Helm-based
  install docs at kuadrant.io; I haven't run that exact path myself, only
  the Red Hat OperatorHub one, so verify the current chart name and repo
  URL there rather than trusting a command from me.

- `keycloak-subscription.yaml`/`keycloak.yaml` use Red Hat's build of the
  Keycloak Operator, pinned to **Keycloak 26.x** (`channel: stable-v26`).
  The upstream Keycloak Operator uses the same CRDs
  (`k8s.keycloak.org/v2alpha1`) and the same `Keycloak`/`KeycloakRealmImport`
  manifests in `keycloak.yaml` should apply unchanged once the operator
  itself is installed — follow the Keycloak Operator's own install guide for
  the current command, matching the 26.x line specifically.

- The MCP Gateway CRDs (`mcp.kuadrant.io/v1alpha1` — `MCPServerRegistration`,
  `MCPVirtualServer`) come from the Kuadrant project too. We only ever
  installed this through `mcp-gateway-subscription.yaml`'s Red Hat
  OperatorHub channel, so I genuinely can't confirm whether it ships in
  Kuadrant's own open-source releases yet or is still Red Hat preview-only —
  check Kuadrant's release notes before assuming it's a straight swap like
  the others.

**Drop these, they're redundant outside OpenShift:**
- `gateway/openshift/gateway.yaml`'s `route.openshift.io/v1` Route object.
  It only exists to bridge OpenShift's default HAProxy ingress to the
  Gateway API's own LoadBalancer Service. On plain k8s, that LoadBalancer
  Service (created automatically once the `istio` GatewayClass is live) is
  already your external entry point. If your cluster has no cloud
  LoadBalancer controller (true for most single-VM setups), you'll want
  MetalLB or a NodePort instead, not a Route.
- Every `oc adm policy add-scc-to-user` command and the custom
  `SecurityContextConstraints` object in
  `backends/openshift/nextgcore/scc-nextgcore-upf.yaml`.
  SecurityContextConstraints is an OpenShift-only concept — plain
  Kubernetes has no equivalent admission layer unless you've deliberately
  turned on Pod Security Admission. In practice this means a stock
  Kubernetes namespace already allows the privileged pods Clabernetes and
  the NextGCore UPF need, with no extra grant at all. If you *have* enabled
  Pod Security Admission, label the namespace instead of hunting for an SCC
  equivalent — this is a real, stable kubectl command, not something that
  drifts between Kubernetes versions:

  ```bash
  kubectl label namespace <your-namespace> \
    pod-security.kubernetes.io/enforce=privileged --overwrite
  ```

Everything else — the MCP servers themselves, the Prism mocks, the
NextGCore NFs, the `HTTPRoute`/`Gateway` objects (standard Gateway API, not
OpenShift-specific) — is plain Kubernetes and should apply unchanged.

## What I learned running this

### Nokia SR Linux got substituted for "SR OS" and nobody noticed for a while

`mcp-telecom`'s device inventory called its three lab routers `nokia_sros`
for weeks. They were never running SR OS — there's no freely distributable
SR OS container image, so the lab always ran Nokia SR Linux instead, a
completely different CLI (YANG-model-driven nested contexts, not SR OS's
flatter `show router X` shape). The tell was in `containerlab.py` the whole
time: its vendor-to-image mapping already pointed `nokia_sros` at
`ghcr.io/nokia/srlinux:latest`. The actual container provisioning was
always SR Linux; only the CLI-command vendor type was wrong. Fixed by
adding a real `nokia_srlinux` vendor type end to end — Netmiko platform key
(`nokia_srl`, not `nokia_srlinux`, a different and unrelated naming
convention from Containerlab's own "kind" string), command mappings
verified live against a real device, device inventory, Containerlab
topology generator. If you're adding a new vendor to `mcp-telecom`, verify
the literal platform-key string against Netmiko's own supported-platform
list, not just against whatever string the container image's name suggests
— the two vocabularies look similar and aren't.

### A Kubernetes pod memory limit doesn't reach into Docker-in-Docker

`mcp-telecom`'s three router pods ran with no memory limit at all for a
while, and when one finally leaked hard enough to take an entire node down,
the first fix (a plain Kubernetes `resources.limits.memory` on the pod)
turned out not to touch the thing actually leaking. Clabernetes' launcher
runs Docker-in-Docker — `dockerd` inside the pod, spawning the real router
container as its own nested container. Traced it from the host: `dockerd`
itself lives inside the pod's own cgroup (correctly bounded by the
Kubernetes limit), but the real `nokia_srlinux` container it spawns lives in
its own **top-level** host cgroup (`/sys/fs/cgroup/docker/<id>`) — a
sibling of `kubepods.slice`, not a child of it, completely outside
Kubernetes' accounting. The pod-level limit was real, correctly enforced,
and irrelevant — it was protecting the launcher's own overhead, not the
router. The actual fix is in `containerlab-topology.yaml`'s per-node
`memory`/`cpu` fields, which Containerlab passes straight through to the
inner `docker create`'s `HostConfig`. If you're running anything
Docker-in-Docker on Kubernetes and trying to bound its memory, check which
cgroup the *inner* process actually landed in before trusting an outer pod
limit — `cat /proc/<pid>/cgroup` on the real process, from the host, not
just reading `memory.current` on the pod's own cgroup, which will look
perfectly healthy while the real workload runs free.

### NextGCore's AMF never actually binds NGAP

No real or simulated gNB/UE traffic can reach this NextGCore deployment:
AMF's config declares `ngap.server: address 0.0.0.0, port 38412`, but
`ss -tln` inside the live pod shows nothing bound on that port at all. Same
class of bug as AMF/UDM's SBI binding to loopback despite declaring
`0.0.0.0` — this dev-profile build consistently declares config sections it
doesn't fully implement. Practical consequence: NWDAF only ever returns
real data for the `NF_LOAD` event type (pure infra-level metrics); every
per-UE/per-NF analytics type (`ABNORMAL_BEHAVIOUR`, `UE_MOBILITY`,
`UE_COMMUNICATION`, etc.) returns HTTP 204 forever, because there's no real
UE session data to report on. Deploying a gNB/UE simulator
([nextgsim](https://github.com/NextgCoreLab/nextgsim)) to fix this was
investigated and abandoned — it can't register with an AMF that isn't
listening, and that isn't a config problem, it's unimplemented behavior in
the NF binary itself. If your seed scenarios ask NWDAF for anything beyond
`NF_LOAD`, expect empty results on this deployment — the
[SDG pipeline](https://github.com/ravisharma5/telco-tool-calling-sdg-pipeline)'s
`seed-scenarios.yaml` already narrows its NWDAF scenario to `NF_LOAD` only
for exactly this reason.

### An h2c client bug silently broke every NWDAF call in production

`mcp-nwdaf` and `mcp-udr` both talk to NextGCore over HTTP/2 h2c (all SBI
endpoints are h2c-only, no TLS, no HTTP/1.1 fallback). The straightforward
implementation — an `httpx` `AsyncClient` wrapping a raw `httpcore`
connection pool as its transport — hits a real bug in the pinned
`httpx`/`httpcore` versions: the pool calls `request.url.scheme.decode()` on
a value `httpx` already passes as a plain `str`, raising `AttributeError`
on every single request. Confirmed against the live NextGCore backend: raw
TCP connects fine, only the httpx/httpcore h2c translation path fails,
meaning every NWDAF analytics call had been failing in production the whole
time this was in place. `mcp/udr/server.py`'s `_H2CClient` drives `httpcore`'s
connection pool directly instead, bypassing the broken layer — `mcp/nwdaf/server.py`
has the same fix now. If you're adding another h2c-only backend here, start
from one of these two, not from a plain `httpx.AsyncClient`.

### ConfigMap-watched backend URLs need an SSRF check, not just a format check

Every server here reads its backend base URL from a ConfigMap, watched live
so the URL can change without a pod restart — useful for pointing a server
at a different mock or a different NextGCore instance on the fly. That also
means a malicious or mistaken ConfigMap value could point a server at an
arbitrary internal address. Every server validates the value starts with
`http://` or `https://` before using it — a minimal check, but it's there on
purpose, not an oversight to clean up.

## Thanks

This is mostly glue and deployment plumbing around other people's real work:

- [MCP-Telecom](https://github.com/Avinash-Amudala/MCP-Telecom), by Avinash
  Amudala — the actual device-CLI server. `mcp/mcp-telecom/` is a vendored,
  modified copy (MIT license, see `mcp/mcp-telecom/NOTICE`); all the real
  SSH/NETCONF/SNMP-to-network-device work is his, not ours.
- [NextGCore](https://github.com/NextgCoreLab/nextgcore) and
  [nextgsim](https://github.com/NextgCoreLab/nextgsim) — the real 5G core
  implementation behind NWDAF/UDR, and the gNB/UE simulator we tried (and
  couldn't get working against this particular core build, see the AMF/NGAP
  note above).
- [Containerlab](https://containerlab.dev/) and
  [Clabernetes](https://github.com/srl-labs/clabernetes) (both SRL Labs) —
  the network-topology tooling and its Kubernetes operator that make the
  Nokia SR Linux lab possible at all, and [Nokia SR
  Linux](https://www.nokia.com/ip-networks/service-router-linux-NOS/) itself
  for shipping a freely distributable, genuinely real NOS image.
- [Netmiko](https://github.com/ktbyers/netmiko) — the multi-vendor device
  CLI library `mcp-telecom` builds on.
- [FastMCP](https://github.com/jlowin/fastmcp) — the Python MCP server
  framework every server here (except `mcp-telecom`, which predates and
  doesn't use it) is generated against.
- [Prism](https://github.com/stoplightio/prism) — the OpenAPI mock server
  behind TMF628/642 and CAMARA (and the fallback for TMF621).
- [TM Forum Open APIs](https://github.com/tmforum-apis),
  [CAMARA Project](https://github.com/camaraproject), and 3GPP specs via
  [jdegre/5GC_APIs](https://github.com/jdegre/5GC_APIs) — the real,
  versioned specs every mock and every MCP tool schema here is generated
  from, not invented.
- Red Hat's MCP Gateway operator, [Kuadrant](https://kuadrant.io/)/Authorino,
  and [Istio](https://istio.io/)/OpenShift Service Mesh — the auth and
  routing layer that makes one gateway, one JWT, in front of all of this
  actually work.

And thanks to whoever on the team ends up debugging the next node failure
or vendor-syntax mismatch here — the README above exists so you don't have
to rediscover these the hard way.
