# University Capstone — Team 3

This repository is **Team 3**'s project for the university **Capstone** course. We use [Nerfstudio](https://github.com/nerfstudio-project/nerfstudio) as the framework to capture scenes, preprocess data, train neural radiance field (NeRF) models, and visualize results.

## Table of contents

- [Installation](#installation)
- [Prepare your own data](#prepare-your-own-data)
- [Train a model](#train-a-model)
- [View a trained model](#view-a-trained-model)

## Installation

We use the official Nerfstudio Docker image instead of installing Python, CUDA, and dependencies on the host.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [NVIDIA GPU drivers](https://www.nvidia.com/Download/index.aspx) with CUDA 11.8 support
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) so Docker can access the GPU (`--gpus all`)

### Pull the image

```bash
docker pull ghcr.io/nerfstudio-project/nerfstudio:latest
```

You can pin a version instead of `latest`, for example `1.1.3`:

```bash
docker pull ghcr.io/nerfstudio-project/nerfstudio:1.1.3
```

### Start an interactive container

Mount your data folder to `/workspace` inside the container. All commands below (`ns-process-data`, `ns-train`, `ns-viewer`) are run inside this shell.

Replace `/folder/of/your/data` with the host path to your captures and outputs, and `/home/<YOUR_USER>` with your Linux username.

```bash
docker run --gpus all \
  -u $(id -u) \
  -v /folder/of/your/data:/workspace/ \
  -v /home/<YOUR_USER>/.cache/:/home/user/.cache/ \
  -p 7007:7007 \
  --rm \
  -it \
  --shm-size=12gb \
  ghcr.io/nerfstudio-project/nerfstudio:latest
```

| Flag | Purpose |
|------|---------|
| `--gpus all` | GPU access (required) |
| `-u $(id -u)` | Run as your user, not root |
| `-v ...:/workspace/` | Your data on the host → `/workspace` in the container (required) |
| `-v .../.cache/` | Reuse downloaded models between runs (recommended) |
| `-p 7007:7007` | Web viewer port (required for training UI) |
| `--shm-size=12gb` | Avoid low default shared memory during training (recommended) |

Inside the container, use paths under `/workspace/` (for example `/workspace/raw` and `/workspace/processed`).

### Build from this repo (optional)

Instead of pulling, you can build locally from the repository root:

```bash
docker build --tag nerfstudio -f Dockerfile .
```

Then use `nerfstudio` as the image name in `docker run` instead of `ghcr.io/nerfstudio-project/nerfstudio:latest`.

## Prepare your own data

Inside the container, preprocess raw data (`video`, `images`, `polycam`, or `record3d`):

```bash
ns-process-data {video,images,polycam,record3d} --data {DATA_PATH} --output-dir {PROCESSED_DATA_DIR}
```

Use `{PROCESSED_DATA_DIR}` for training.

## Train a model

Train on your preprocessed data with **nerfacto** (recommended for real-world scenes):

```bash
ns-train nerfacto --data {PROCESSED_DATA_DIR}
```

Training writes checkpoints and a config under `outputs/`. The terminal prints a link to the live training viewer when it starts.

To resume or continue from a checkpoint:

```bash
ns-train nerfacto --data {PROCESSED_DATA_DIR} --load-dir {outputs/.../nerfstudio_models}
```

List other methods and options:

```bash
ns-train --help
ns-train nerfacto --help
```

## View a trained model

Open the viewer for an existing run using the config saved in `outputs/`:

```bash
ns-viewer --load-config {outputs/.../config.yml}
```

Replace `{outputs/.../config.yml}` with the path to your run's `config.yml`.
