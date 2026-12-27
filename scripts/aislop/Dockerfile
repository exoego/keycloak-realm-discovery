# The image that scripts/aislop.sh runs. It holds aislop and nothing else.
# The build has the network and no project file. The scan runs from this image with no network.

FROM node:26-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e
# renovate: datasource=npm depName=aislop
ARG AISLOP_VERSION=0.20.1
RUN npm install --prefix /opt/aislop --ignore-scripts --no-audit --no-fund --loglevel=error \
        "aislop@${AISLOP_VERSION}" \
    && npm cache clean --force
ENV PATH=/opt/aislop/node_modules/.bin:$PATH
USER node
ENTRYPOINT ["aislop"]
