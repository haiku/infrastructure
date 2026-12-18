# KeyCloak

KeyCloak is an off the shelf, open-source SSO system which Haiku uses to manage the user base and syndicate authentication across applications.

## Pre-requisites / assumptions

The following are required to follow these instructions.

- Vanilla Debian host
- `podman`, `make`, `ncat`
- Google Chrome

## Version upgrades

Bump the version in the file `VERSION` as well as 2x in the `Dockerfile`. Make sure that testing is performed on the new version as noted below.

## Image Repository

You can see all the pushed images [at the GitHub Container Registry](https://github.com/haiku/infrastructure/pkgs/container/keycloak).

## Release

## Build

There's a specific container build of KeyCloak which has the Haiku branding added. You can build this with `make`.

### Test

The build needs to be tested to ensure the brand works because it can break on version upgrades. To test run `make test`. This will run KeyCloak container in debug mode and will expose ports;

- `8080:8080`
- `8443:8443`

Remap `:443` to `8443` for testing by running this in a terminal;

```
sudo ncat -lk 443 --sh-exec "ncat localhost 8443"
```

Now launch Chrome with security disabled, a temporary user directory and remapping of the Haiku SSO domain;

```
mkdir /tmp/haiku-test-google-chrome-user
google-chrome --allow-running-insecure-content --user-data-dir=/tmp/haiku-test-google-chrome-user --host-resolver-rules="MAP sso.haiku-os.org 127.0.0.1"
```

In the open browser, visit `https://sso.haiku-os.org`. You are expecting to see the Haiku branding etc... To make sure you are seeing the test instance, terminate the running KeyCloak container and again visit this URL; it should fail.

### Push image

You'll need to make a GitHub classic access token in the UI. Allow `write:packages`. Authenticate `podman` for the GitHub Container Registry.

```
podman login ghcr.io -u YOUR_GITHUB_USERNAME
```

Now it should be possible to run `make push` to push the built image to the Container Registry. Check in the [web UI](https://github.com/haiku/infrastructure/pkgs/container/keycloak) to confirm that the image has been successfully pushed.

Logout `podman` from the Container Registry;

```
podman logout ghcr.io
```




