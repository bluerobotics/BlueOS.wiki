# Style-guide
## Frontend
1. Code-style
    - Code-style is defined on the `eslint` configuration file. What passes it is considered valid. New rules can/will come with time.
    - Exception to the rule above are variables names. While all other identifiers should follow the [Google Javascript conventions](https://google.github.io/styleguide/jsguide.html#naming), variables should use snake_case, to make them compatible with external APIs. 
2. Files-naming
    - Vue files use PascalCase while other files (e.g.: .ts) uses camel_case.

# How to build
1. Install docker
   - Each operating system has a different way, but it's recommended to install the latest version, check the [docker installation instructions](https://docs.docker.com/get-docker/).
   - Make sure you follow the instructions to [manage docker as a non-root-user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user).

## Build with buildx
1. Install [docker buildx](https://docs.docker.com/buildx/working-with-buildx/)
2. Enable docker experimental features
   - You can check that with `docker version`
   - For more information check [docker experimental README](https://github.com/docker/cli/blob/master/experimental/README.md)
3. Create a node to for armv7 with the correct configuration
   - ` docker buildx create --use --platform=linux/arm/v7 --buildkitd-flags '--allow-insecure-entitlement network.host --allow-insecure-entitlement security.insecure' --name arm-builder`
4. Pull latest changes to avoid building everything from scratch
   - `docker pull --platform linux/arm/v7 bluerobotics/blueos-core:master`
5. Go inside the core folder
6. Build it
   - Be aware that crosscompiling the **core image** will take some time in a good computer.
   - `docker buildx build --allow security.insecure --platform linux/arm/v7 . -t yourdockerhubuser/blueos-core:yournewtag --push --build-arg VITE_APP_GIT_DESCRIBE=$(git describe --long --always --dirty --all) --output type=registry --progress=plain`
   > You can replace `yournewtag` with `$(git rev-parse --abbrev-ref HEAD)` to create images based on your development branch name

# Run the newly built image
1. Navigate to http://blueos.local:8081 and the new tag should show in VersionChooser when using your remote name

# Access docker terminal
You can access it via: `sudo docker exec -it blueos-core /usr/bin/tmux`

# Frontend
1. To develop the frontend first [install yarn](https://classic.yarnpkg.com/en/docs/install) on your system.
2. Go to the frontend folder with `cd core/frontend`
3. Install the necessary packages with `yarn install`
4. Now just do your changes and try them with `yarn serve`

You can also lint your code anytime with `yarn lint`

## Know problems
Is know that qemu-arm-static version 5.2.0 has DNS problems, so git clone step may fail, for more information check [this builx issue](https://github.com/docker/buildx/issues/528).
- Check qemu-arch-extra


# Improve your development flow

You can build BlueOS locally in the development machine and upload to the BlueOS computer with:

```sh
docker buildx build --platform linux/arm64/v8 \
  --build-arg GIT_DESCRIBE_TAGS="$(git describe --tags --long --always)" \
  --build-arg VITE_APP_GIT_DESCRIBE="$(git describe --long --always --dirty --all)" \
  --tag developer_name/blueos-core:dev-tag \
  --file core/Dockerfile --output type=docker,dest=/tmp/dev-tag-arm64.tar ./core \
  && docker -H tcp://BLUEOS_IP:2375 load -i /tmp/dev-tag-arm64.tar
```

You can also do changes in the running BlueOS Version and commit a new BlueOS Version to share with others if necessary.

```sh
docker container ls
docker commit CONTAINER_ID DEV_USER/blueos-core:DEV_TAG
``` 
