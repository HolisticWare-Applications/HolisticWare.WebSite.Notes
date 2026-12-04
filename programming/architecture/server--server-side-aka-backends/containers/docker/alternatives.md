# Docker altertnatives

*   https://docs.google.com/spreadsheets/d/1ZT8m4gpvh6xhHYIi4Ui19uHcMpymwFXpTAvd3EcgSm4/edit?gid=0#gid=0

## Podman

*   https://podman.io/

*   https://github.com/containers/

*   https://github.com/containers/podman

*   https://github.com/containers/podman-tui

*   https://github.com/containers/podman-desktop-extension-ai-lab

*   https://github.com/containers/ramalama

*   https://github.com/containers/ai-lab-recipes

```shell
brew \
    uninstall \
        --formula \
            podman

brew \
    uninstall \
        --cask \
            podman-desktop



            brew \
    tap \
        slp/krunkit
brew \
    install \
        --formula \
            krunkit

brew \
    install \
        --formula \
            podman

brew \
    install \
        --cask \
            podman-desktop

```

*   .NET 8 Aspire - Local development with Docker, and Podman

    *   https://www.youtube.com/watch?v=aV-e4CFMT_w

```
mkdir -p $HOME/.config/containers/
echo -e "[registries.search]\nregistries = ['docker.io']" | tee $HOME/.config/containers/registries.conf
echo -e "[registries.search]\nregistries = ['mcr.microsoft.com']" | tee $HOME/.config/containers/registries.conf
```

## `container`

*   https://github.com/apple/container


## Orbstaxk

*   https://orbstack.dev/


## `containerd`

*   https://github.com/containerd/containerd

*   https://containerd.io/


## Colima

*   https://github.com/abiosoft/colima

```
brew install colima
```

## Docker

```shell
brew \
    uninstall \
        --formula \
            docker

brew \
    uninstall \
        --formula \
            docker-compose

brew \
    uninstall \
        --cask \
            docker-desktop

brew \
    install \
        --formula \
            docker

brew \
    install \
        --formula \
            docker-compose

brew \
    install \
        --cask \
            docker-desktop
```