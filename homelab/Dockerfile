# Imagem "tools" do Arcane com o acfs e o trivy recompilados com um Go mais novo.
# O restante (busybox, certificados) vem da imagem oficial.
ARG GO_VERSION=1.27.5
ARG ACFS_VERSION=0.10.5
ARG TRIVY_VERSION=0.77.0

FROM golang:${GO_VERSION}-alpine AS trivy
ARG TRIVY_VERSION
RUN apk add --no-cache git
RUN git clone --depth 1 --branch "v${TRIVY_VERSION}" https://github.com/aquasecurity/trivy.git /trivy
WORKDIR /trivy
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    go get golang.org/x/net@v0.64.0 \
 && CGO_ENABLED=0 go build -p 2 -trimpath \
      -ldflags "-s -w -X github.com/aquasecurity/trivy/pkg/version/app.ver=${TRIVY_VERSION}" \
      -o /out/trivy ./cmd/trivy

FROM golang:${GO_VERSION}-alpine AS acfs
ARG ACFS_VERSION
RUN apk add --no-cache git
RUN git clone --depth 1 --branch "acfs/v${ACFS_VERSION}" https://github.com/getarcaneapp/kit.git /kit
WORKDIR /kit/acfs
RUN pkg=kit.getarcane.app/acfs/internal/version \
 && CGO_ENABLED=0 go build -trimpath -buildvcs=false \
      -ldflags "-s -w -X $pkg.Version=v${ACFS_VERSION} -X $pkg.Revision=$(git rev-parse HEAD) -X $pkg.BuildTime=$(TZ=UTC git log -1 --format=%cd --date=format-local:%Y-%m-%dT%H:%M:%SZ)" \
      -o /out/acfs ./cmd

FROM ghcr.io/getarcaneapp/tools@sha256:1f4661a98a960521347c43eabf964016d667eb9a64796ec54c43c688aebeedf7
ARG GO_VERSION
LABEL app.getarcane.tools.acfs.go-version="${GO_VERSION}"
COPY --from=acfs /out/acfs /usr/local/bin/acfs
COPY --from=trivy /out/trivy /usr/local/bin/trivy
