# Base image pinned by digest; Dependabot proposes updates.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:305dcef4d002898941a92580ab0014cacecf6a6ea368abc9a9707cbf979e1c9d
COPY . $SRC/control-gap-analyzer
WORKDIR $SRC/control-gap-analyzer
COPY .clusterfuzzlite/build.sh $SRC/
