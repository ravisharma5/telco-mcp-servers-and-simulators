# Parameterized Prism mock server image
# Build context: backends/ directory
# Usage: podman build --build-arg SPEC_FILE=specs/<spec-file> -f prism/Dockerfile -t prism-<api> backends/

FROM stoplight/prism:5

# Accept the spec file path as a build argument (relative to build context)
ARG SPEC_FILE
RUN test -n "$SPEC_FILE" || (echo "ERROR: SPEC_FILE build arg is required" && exit 1)

# Bake the vendored spec into the image -- no network fetch at deploy time
COPY ${SPEC_FILE} /specs/api.yaml

# Production mode avoids Prism's verbose request/response logging overhead
ENV NODE_ENV=production

# Prism entrypoint
ENTRYPOINT ["node", "dist/index.js"]

# Static (example-based) mode, NOT --dynamic. Prism's dynamic mode isn't just
# unrealistic (Lorem-Ipsum-style values in otherwise-correct fields) -- for
# schemas with oneOf/discriminator polymorphism (e.g. CAMARA's Circle/Polygon
# Area, Device identifier union), it goes further and fabricates WRONG
# STRUCTURE: garbled property names in place of real ones (e.g. "center"/
# "radius" replaced by "et_0e_"/"tempor36"), missing required nested objects,
# and areaType/device-identifier flip-flopping per call regardless of the
# request. That's not safe input for execution-verified training data -- it
# actively teaches a model incorrect API contracts, not just unrealistic
# values. Static mode returns one of the spec's vendored named examples
# verbatim (schema-correct, but identical across calls). Enriching the specs
# with more realistic named examples is the right long-term fix for variety;
# until that's done, static mode is the safe default -- correctness over
# per-call variety.
# Bind to 0.0.0.0 so the mock is reachable from outside the container
CMD ["mock", "-h", "0.0.0.0", "-p", "4010", "-m", "false", "/specs/api.yaml"]
