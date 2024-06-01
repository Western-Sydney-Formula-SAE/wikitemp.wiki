Get yourself a MicroSD card with at least 64GB of storage and 100GB/s write speed.

Install Balena Etcher and write the [Ubuntu 20 image](https://github.com/Qengineering/Jetson-Nano-Ubuntu-20-image) to the SD card.

Power up the Jetson and SSH into it or use a monitor & keyboard setup.

Here's the setup process for the docker image:

```sh
# Clone and enter the Dockerfile
git clone https://github.com/atinfinity/l4t-ros2-docker/ && cd l4t-ros2-docker/humble
# Build the Docker image
docker build --build-arg UID=$(id -u) --build-arg GID=$(id -g) -t l4t-ros2:humble .
```

You can launch it with:

```sh
xhost +
docker run -it --rm --net=host --runtime nvidia -e DISPLAY=$DISPLAY -v /tmp/.X11-unix/:/tmp/.X11-unix l4t-ros2:humble bash
```