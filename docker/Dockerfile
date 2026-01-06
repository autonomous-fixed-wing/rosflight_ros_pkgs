# syntax=docker/dockerfile:1
ARG ROS_DISTRO

# Base image
FROM osrf/ros:${ROS_DISTRO}-desktop
ENV ROS_DISTRO=${ROS_DISTRO}
SHELL [ "/bin/bash", "-c" ]

ARG USER
ARG UID
ARG GID
ARG USER_PASSWORD

# Update system
RUN apt update \
    && apt upgrade -y

# Install utilities/packages
RUN apt install \
    ros-dev-tools \
    vim \
    tmux \
    -y
    # ros-${ROS_DISTRO}-plotjuggler-ros \

# Remove ubuntu user, create user
RUN userdel -r ubuntu \
    && groupadd -g ${GID} ${USER} \
    && useradd -u ${UID} -g ${GID} -ms /bin/bash ${USER} \
    && usermod -aG sudo,dialout,plugdev ${USER} \
    && echo "${USER}:${USER_PASSWORD}" | chpasswd

# Update .bashrc
RUN <<EOF cat >> /home/${USER}/.bashrc
# Setup ROS environment variables
source /opt/ros/${ROS_DISTRO}/setup.sh
source /rosflight_ws/install/setup.sh
# Add autocompletion for ROS commands with bash
eval $(register-python-argcomplete ros2)
eval $(register-python-argcomplete colcon)
# Temporary fix for running ROS in Docker
ulimit -n 1024
EOF

# Set Tmux config
COPY <<EOF /home/${USER}/.tmux.conf
# Enable mouse navigation
set -g mouse on
# Change prefix from C-b to C-a
set -g prefix C-a
unbind-key C-b
bind-key C-a send-prefix
EOF

# Install dependencies and build
WORKDIR /rosflight_ws
COPY src tmp
RUN rosdep update \
    && rosdep install --from-paths . --ignore-src -y \
    && rm -rf tmp

USER ${USER}
ENTRYPOINT [ "/bin/bash" ]

