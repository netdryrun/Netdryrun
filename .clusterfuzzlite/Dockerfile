# ClusterFuzzLite build image for the Atheris fuzzers in fuzz/ (.github/workflows/cflite.yml). Pinned by digest;
# Dependabot (docker, /.clusterfuzzlite) proposes updates.
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:febf673cdf02b4bce82d4fcc62e3fefcb3a8699e120f89ed65337a7c47782daa
COPY . $SRC/netdryrun
WORKDIR $SRC/netdryrun
COPY .clusterfuzzlite/build.sh $SRC/
