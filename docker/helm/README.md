# Open5GS image for Gradiant Helm charts

## Physical cluster image for AMD64 and ARM64

`docker.io/bmarujo/open5gs:dnn-8826ffb868a2-multiarch` is available on Docker
Hub. Pin OCI index `sha256:6fc8d8cc484a5bcd529411f4a69349cd4ca83ff0ad5af3979d77c6ff5de37bbf`
in the Helm values. The index contains these two runnable images.

| Platform | Manifest digest |
| --- | --- |
| `linux/amd64` | `sha256:13e6c331afc0fd15a4247de6787d2b81355a135e7e3eef66b3f4f7c28deacc0b` |
| `linux/arm64` | `sha256:631a3eb8293e73927c6ddebece360f2ea56ad8099910fdc966128bfaf40aa18c` |

The AMD64 manifest is reused from the physical cluster's deployed baseline.
The ARM64 build uses the same Open5GS revision `8826ffb868a25235b746b674805a562e11a825aa`
and the same two Meson vendors. It was cross-compiled with Ubuntu's AArch64 GCC
13.3 and an Ubuntu 24.04 ARM64 sysroot. The AMD64 rebuild and the ARM64 build
each passed `core`, `crypt`, `unit`, `smf-selection` and `eir-fsm`. The ARM64
tests ran through QEMU with loopback entries in the test sysroot. The public
ARM64 image passed the SMF/UPF version checks and started a UPF with a TUN
interface and PFCP/GTP-U sockets in an isolated container. Gradiant chart
2.3.4 rendered the new index digest for both the UPF container and its init
container. A native Jetson rollout and a UE session through that UPF are pending.

The physical cluster's AMD64 baseline is
`docker.io/bmarujo/open5gs:dnn-8826ffb868a2`. See the
[upstream merge and cluster report](../../docs/design/dynamic-dnn-upstream-merge.md)
for the source revision, regression results and rollback evidence.

This image contains all Open5GS NF executables from one source snapshot. The
chart chooses the daemon per Pod. It supplies Bash, iproute2, iptables and the
capture/probe tools used by Gradiant's UPF init container and probes. Configuration
lives under `/opt/open5gs/etc/open5gs`, matching the charts. The entrypoint forwards
arguments/signals without creating TUN devices; the chart owns that setup.

The multi-stage Dockerfile compiles with Meson/Ninja, runs core/crypt/unit/selector
tests, installs into `/opt/open5gs`, then copies that installation into a compatible
Ubuntu 24.04 runtime. Do not copy binaries built against newer libraries into an
older Gradiant Debian runtime. Both modified daemons and shared libraries must
come from this build. No subscriber or registry credentials belong in the image.

Build context contains `source/` (recorded Git revision plus the pinned Meson
vendors), this Dockerfile and `entrypoint.sh`. The default Ubuntu toolchain
installs dependencies for the target platform. Meson installs libraries under
`/opt/open5gs/lib` on both AMD64 and ARM64. The runtime also registers the
architecture-specific directory used by the Prometheus CMake subproject. The
historical toolchain is
`open5gs-pfcp-codec-build:20261007`, ID
`sha256:7e59045bafddbee78b43ed533388cde5da77da3a5b80c807ac2f2f561013a551`.
A public image's consumers do not need the builder. Pass a pinned runtime digest,
REVISION and CODE_SHA256 build arguments, and record the resulting registry digest.
The source snapshot includes the complete local implementation; the upstream
Gradiant recipe's unmodified upstream Git clone would omit it.

Only SMF/UPF workloads need this image for the dynamic-DNN feature. Enable learning
and advertisement separately in complete Helm `customOpen5gsConfig` objects.
Set explicit persistent pool IDs, preserve compatible SMF/UPF pools and verify N4,
N3 and return routing. Legacy OR/location and fallback are unchanged.

Packaging is adapted to the runtime contract of Gradiant 5g-charts; their original
multi-stage image recipe is at
https://github.com/Gradiant/5g-images/blob/0e5a69cf83c120ce817a7ded5fa8d35b46cbeab6/images/open5gs/Dockerfile.

## Build both platforms

Run from the root of the fork. The example uses BuildKit's `docker-container`
driver. An ARM64 builder runs the ARM64 steps natively. An AMD64 builder with
BuildKit's QEMU support can run the same steps under emulation.

```bash
set -euo pipefail
revision=8826ffb868a25235b746b674805a562e11a825aa
code_sha256=a66c3d32823b8f1bd428b7514508cb05ea89f645b859f10ae2975dbca0736c05
context=$(mktemp -d)
mkdir "$context/source"
git archive "$revision" | tar -xf - -C "$context/source"

for vendor in freeDiameter:14725af3ba0edbf9ff61c4e3239ed42464423b2e \
              prometheus-client-c:a58ba25bf87a9b1b7c6be4e6f4c62047d620f402; do
  name=${vendor%:*}
  commit=${vendor#*:}
  destination="$context/source/subprojects/$name"
  mkdir "$destination"
  curl -fsSL "https://codeload.github.com/open5gs/$name/tar.gz/$commit" |
    tar -xz --strip-components=1 -C "$destination"
done

cp docker/helm/Dockerfile docker/helm/entrypoint.sh "$context/"
docker buildx create --name open5gs-multiarch --driver docker-container
docker buildx build --builder open5gs-multiarch --platform linux/amd64,linux/arm64 \
  --build-arg REVISION="$revision" --build-arg CODE_SHA256="$code_sha256" \
  --output "type=oci,dest=$context/open5gs.oci.tar" "$context"
```

An OCI index lets containerd select the corresponding OS and CPU architecture
using one image reference. For Helm, pin the index digest in `upf.image.digest`
and use the same reference for any SMF that needs the custom build. A
platform-specific manifest digest limits the reference to that platform.

## Historical single-platform builds

Validated public build (2026-11-04):
`docker.io/bmarujo/open5gs:dnn-055eb4a770d0`, pinned registry digest
`sha256:1e125d1f016fa9f3df6354588ebdaee2e281c637157f923003cf0570546d37fa`.
Anonymous manifest access and actual Kubernetes imageIDs were verified.
Gradiant umbrella chart 2.3.4 required no template modifications. See
[the cluster report](../../docs/design/dynamic-dnn-cluster.md) for exact scope,
first-request evidence, mixed-version SBI refresh and the unavailable edge worker.

To build a fresh local Helm image, use a new context with `source/` from the
verified final source archive (or `prepare-build.py` with its pinned Git vendors).
Copy this Dockerfile and `entrypoint.sh` to that context root. Read the full
core hash and revision from its recorded `source-identity.json`; include the
dirty patch in the source archive when the revision is uncommitted.

```sh
docker tag sha256:7e59045bafddbee78b43ed533388cde5da77da3a5b80c807ac2f2f561013a551 \
  open5gs-pfcp-toolchain:sha256-7e59045bafdd
test "$(docker image inspect --format '{{.Id}}' open5gs-pfcp-toolchain:sha256-7e59045bafdd)" \
  = sha256:7e59045bafddbee78b43ed533388cde5da77da3a5b80c807ac2f2f561013a551
docker build --pull=false \
  --build-arg TOOLCHAIN_IMAGE=open5gs-pfcp-toolchain:sha256-7e59045bafdd \
  --build-arg REVISION=384a54f4d9a0096e12fd1d231df8a2e2b524dd4a \
  --build-arg CODE_SHA256=d8e528dfc3abe4c66856b8f75e364d8bac1758eebbff2b61ab9c52781bf5242c \
  -t bmarujo/open5gs:dnn-384a54f4d9a0 /path/to/fresh-context
```

This form was executed for the `dnn-384a54f4d9a0` publication, using a verified fresh
source/vendor context. A bare `sha256:<config-id>` in BuildKit FROM is interpreted
as an image repository, so the verified local tag is required. Compilation/tests
execute in the Dockerfile; runtime packages need network access and are not
version-locked. Record the resulting image ID and verify its
tools/configuration/privileges before choosing a tag/digest for a rollout.
Publication and Helm upgrade are separate actions; no push is included above.
