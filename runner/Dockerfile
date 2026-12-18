FROM ghcr.io/actions/actions-runner:2.339.1@sha256:c42d2486c3e48af611257202bf1616cceaa916d5b56d5a1c84a5a138d206e84f

ARG GH_VERSION=2.107.0

USER root
# gh's .deb is checked against the checksums file from the same release.
RUN ARCH=$(dpkg --print-architecture) \
    && DEB="gh_${GH_VERSION}_linux_${ARCH}.deb" \
    && cd /tmp \
    && curl -fsSLO "https://github.com/cli/cli/releases/download/v${GH_VERSION}/${DEB}" \
    && curl -fsSL "https://github.com/cli/cli/releases/download/v${GH_VERSION}/gh_${GH_VERSION}_checksums.txt" \
         | grep " ${DEB}$" | sha256sum -c - \
    && dpkg -i "${DEB}" \
    && rm "${DEB}"

# The upstream runner image lags behind Ubuntu's security updates, so upgrade its
# packages here (e.g. perl USN-9884-1, curl USN-9886-1).
# dirmngr is required by sonarqube-scan-action v8+ which verifies the
# scanner binary signature via GPG keyserver lookups before running.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && apt-get install -y --no-install-recommends dirmngr \
    && rm -rf /var/lib/apt/lists/*
USER runner
