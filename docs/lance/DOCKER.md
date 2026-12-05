# LANCE: llama-server in a container

`docs/lance/docker-compose.yml` builds `llama-server` from this tree with CUDA and runs it with a quantized
K/V cache. It uses the existing `.devops/cuda.Dockerfile` (target `server`) unchanged; see
[docs/docker.md](../docker.md) for the Dockerfile itself and for what the host needs
(NVIDIA driver and the NVIDIA Container Toolkit).

Status, 2026-12-05: built and run once, on one machine. The image was built from a fresh clone of this branch
with `LANCE_CUDA_ARCH=75-real` (15 minutes, 4.2 GB, CUDA 12.8.1) and run on a Quadro RTX 8000 with Qwen3.8 27B
at a 32,768-token context, with `q8_0` and with `q4_0`: the server came up healthy, answered chat requests, and
was reachable from the host only. Not done: the default build for all GPU generations was stopped at 56% after
20 minutes and never finished; no other card was tried; speed in the container was only compared at a short
context, where it shows no difference. The numbers in [DECISIONS.md](DECISIONS.md) are from native builds.

## Usage

From the repository root:

```sh
LANCE_MODEL_DIR=/path/to/models LANCE_MODEL_FILE=model.gguf LANCE_CUDA_ARCH=89-real \
    docker compose -f docs/lance/docker-compose.yml up --build
```

Set `LANCE_CUDA_ARCH` to your card's generation: `75-real` for RTX 20-series, `86-real` for 30-series,
`89-real` for 40-series, `120-real` for 50-series. Left unset, the image is built for every generation, which
takes hours. Give the same value on every `docker compose` command (or put it in `docs/lance/.env`); the image
name does not record it, so a later `up --build` without it starts the long build.

On a machine with several GPUs the service takes all of them. To pin one, put this in a second file, for
example `gpu.yml`, with the index `nvidia-smi` shows for the card:

```yaml
services:
  llama-server:
    deploy:
      resources:
        reservations:
          devices: !override
            - driver: nvidia
              device_ids: ["0"]
              capabilities: [gpu]
```

and name both files on every command: `docker compose -f docs/lance/docker-compose.yml -f gpu.yml up --build`.
The `!override` tag is needed (Docker Compose 2.24.4 or newer): without it Compose adds the entry to the list
and keeps `count: all`, which is not a valid reservation. This is the form our test used, with Compose 2.32.4.

The server listens on port 8080 of the host, on 127.0.0.1 only. No API key is configured; set `LANCE_BIND=0.0.0.0`
only on a network you trust.

| variable | default | meaning |
|---|---|---|
| `LANCE_MODEL_DIR` | (required) | host directory with the GGUF file, mounted read-only at `/models` |
| `LANCE_MODEL_FILE` | (required) | name of the GGUF file in that directory |
| `LANCE_KV_TYPE` | `q8_0` | type of the K/V cache (`--cache-type-k`, `--cache-type-v`), `q8_0` or `q4_0` for the direct load |
| `LANCE_CTX_SIZE` | `0` | context size, 0 = the model's full context; for a first try set a small one such as `32768` |
| `LANCE_N_GPU_LAYERS` | `999` | layers to offload |
| `LANCE_PORT` | `8080` | port on the host |
| `LANCE_BIND` | `127.0.0.1` | address on the host the port is bound to |
| `LANCE_CUDA_VERSION` | `12.8.1` | build argument `CUDA_VERSION` of the Dockerfile |
| `LANCE_CUDA_ARCH` | `default` | build argument `CUDA_DOCKER_ARCH` of the Dockerfile, see above |

Any other `llama-server` option that has an `LLAMA_ARG_...` variable can be added to `environment:`.

With a model that thinks before it answers, a short reply can come back with an empty `content` and the text
in `reasoning_content`; ask for more tokens.

## The hiperf switch

Outside a container `scripts/hiperf <command>` runs a command with `GGML_CUDA_FA_MMA_REROUTE_VEC=1`. The
`server` image does not contain the script, so the compose file has the variable as a commented line under
`environment:`. Uncomment it to also use the MMA kernel for the ops where the vec kernel is selected by
default. That is faster for single-token decode and the output can differ slightly from upstream, see
[DECISIONS.md](DECISIONS.md) entry 1.
