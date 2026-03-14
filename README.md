# python_devcontainer

Python development container for VS Code that supports both Docker and Podman.

This devcontainer provides a reproducible Python environment,
and can be used with either Docker or Podman as the container runtime.

## Features

- Works with VS Code Dev Containers
- Works with VS Code Jupyter integration
- Supports Docker and Podman
- Non-root user inside container
- UID/GID matching with host
- Forwards host SSH keys for Git access

---

## Requirements

- VS Code
- Dev Containers extension
- Docker or Podman installed on Host

---

## Prerequisite
### Using with Podman
#### Install and verify podman
Make sure that podman is installed and accessible
```bash
$ podman --version
```
#### Configure VS Code to use Podman
Open VS Code settings for workspace
- `Ctrl + Shift + P` -> Preference Open Workspace Settings
- Search `containers.containerClient` and set it to `podman`. This tells the VS Code Dev Containers extension to use Podman instead of Docker.

### Using with Docker
TODO : Test and Write

## Open project in VS Code
Clone this repository (if you haven’t already) and open it in VS Code.

## Start Devcontainer
Press Ctrl + Shift + P → Dev Containers: Reopen in Container

## Run hello world inside devcontainer
```
python example/hello_world.py 
```
or

Open file [hello_world.ipynb](example/hello_world.ipynb) and click on `Run All` button.