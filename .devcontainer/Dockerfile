# base image
ARG PYTHON_VERSION=3.14
FROM python:${PYTHON_VERSION}-slim-trixie

ARG DEBIAN_FRONTEND=noninteractive

# install apt packages and dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    sudo git make curl gnupg2 wget ca-certificates openssh-client

ARG USERNAME=devcontainer
ARG USER_UID=1000
ARG USER_GID=1000
# add $USER to usergroup
RUN groupadd --gid ${USER_GID} ${USERNAME} &&\
    useradd --uid ${USER_UID} --gid ${USER_GID} -m ${USERNAME} -s /bin/bash && \
    usermod -aG sudo ${USERNAME} && \
    echo "${USERNAME}:${USERNAME}_docker" | chpasswd

# timezone
ENV TZ="Etc/UTC"

# locale
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8

# user
USER ${USERNAME}

# ipykernel for Jupyter Notebooks
RUN python3 -m pip install ipykernel -U --user --force-reinstall

# working directory
ARG REPOSITORY_NAME=python_devcontainer
WORKDIR /${REPOSITORY_NAME}

# entry point
ENTRYPOINT ["/bin/bash"]