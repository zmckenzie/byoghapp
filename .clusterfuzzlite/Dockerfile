# ClusterFuzzLite build image. The base image is pinned by digest; Dependabot
# (docker ecosystem, /.clusterfuzzlite) keeps it current.
FROM gcr.io/oss-fuzz-base/base-builder-javascript:ubuntu-24-04@sha256:b80927aaf84f7d0437f0678f010e3be58766258f5efe3d6cf907cd7a6e0b3889
COPY . $SRC/byoghapp
WORKDIR $SRC/byoghapp
COPY .clusterfuzzlite/build.sh $SRC/
