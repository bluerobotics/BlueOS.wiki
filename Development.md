1. Install docker
   - Each operating system has a different way, but it's recommended to install the latest version, check the [docker installation instructions](https://docs.docker.com/get-docker/).
2. Install [docker buildx](https://docs.docker.com/buildx/working-with-buildx/)
3. Enable docker experimental features
   - You can check that with `docker version`
   - For more information check [docker experimental README](https://github.com/docker/cli/blob/master/experimental/README.md)
4. Pull latest changes to avoid building everything from scratch
   - `docker pull --platform linux/arm/v6 bluerobotics/companion-core:master`
5. Build it
   - Be aware that crosscompiling the **core image** will take some time in a good computer.
   - `docker buildx build --platform linux/arm/v6 . -t user/companion-core --push --output type=registry --progress=plain`
