# LANCE: llama-server in a container

`docs/lance/docker-compose.yml` builds `llama-server` from this tree with CUDA and runs it with a quantized
K/V cache. It uses the existing `.devops/cuda.Dockerfile` (target `server`) unchanged; see
[docs/docker.md](../docker.md) for the Dockerfile itself and for what the host needs
(NVIDIA driver and the NVIDIA Container Toolkit).

Status: the compose file was checked for syntax only (parsed as YAML, variables and paths checked by hand).
The image was not built and the service was not started with it. The numbers in
[DECISIONS.md](DECISIONS.md) are from native builds, not from this image.

## Usage

From the repository root:

```sh
LANCE_MODEL_DIR=/path/to/models LANCE_MODEL_FILE=model.gguf \
    docker compose -f docs/lance/docker-compose.yml up --build
```

The server listens on port 8080 of the host, on 127.0.0.1 only. No API key is configured; set `LANCE_BIND=0.0.0.0`
only on a network you trust.

| variable | default | meaning |
|---|---|---|
| `LANCE_MODEL_DIR` | (required) | host directory with the GGUF file, mounted read-only at `/models` |
| `LANCE_MODEL_FILE` | (required) | name of the GGUF file in that directory |
| `LANCE_KV_TYPE` | `q8_0` | type of the K/V cache (`--cache-type-k`, `--cache-type-v`), `q8_0` or `q4_0` for the direct load |
| `LANCE_CTX_SIZE` | `0` | context size, 0 = from the model |
| `LANCE_N_GPU_LAYERS` | `999` | layers to offload |
| `LANCE_PORT` | `8080` | port on the host |
| `LANCE_BIND` | `127.0.0.1` | address on the host the port is bound to |
| `LANCE_CUDA_VERSION` | `12.8.1` | build argument `CUDA_VERSION` of the Dockerfile |
| `LANCE_CUDA_ARCH` | `default` | build argument `CUDA_DOCKER_ARCH` of the Dockerfile |

Any other `llama-server` option can be added to `environment:` as its `LLAMA_ARG_...` variable.

## The hiperf switch

Outside a container `scripts/hiperf <command>` runs a command with `GGML_CUDA_FA_MMA_REROUTE_VEC=1`. The
`server` image does not contain the script, so the compose file has the variable as a commented line under
`environment:`. Uncomment it to also use the MMA kernel for the ops where the vec kernel is selected by
default. That is faster for single-token decode and the output can differ slightly from upstream, see
[DECISIONS.md](DECISIONS.md) entry 1.
