# ClusterFuzzLite build image for the Atheris fuzzers in fuzz/ (.github/workflows/cflite.yml). Pinned by digest;
# Dependabot (docker, /.clusterfuzzlite) proposes updates.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:305dcef4d002898941a92580ab0014cacecf6a6ea368abc9a9707cbf979e1c9d
COPY . $SRC/netdryrun
WORKDIR $SRC/netdryrun
COPY .clusterfuzzlite/build.sh $SRC/
