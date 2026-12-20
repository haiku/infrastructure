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

**NOTE**; There is a GitHub Action which will perform the `push` on merge. 

You'll need to make a GitHub classic access token in the UI. Allow `write:packages`. Authenticate `podman` for the GitHub Container Registry.

```
podman login ghcr.io -u YOUR_GITHUB_USERNAME
```

Now it should be possible to run `make push` to push the built image to the Container Registry. Check in the [web UI](https://github.com/haiku/infrastructure/pkgs/container/keycloak) to confirm that the image has been successfully pushed.

Logout `podman` from the Container Registry;

```
podman logout ghcr.io
```

## Deploy

Locally, update the file `deployments/sso.yml` to set the container version for;

```
...
      containers:
      - name: keycloak
        image: ghcr.io/haiku/keycloak:111.222.333-development
...        
```

Scale the deployment down with;

```
haiku-kubectl scale deployment/keycloak --replicas 0
```

[Backup](docs/service/sso.md#backup) the KeyCloak database and check the backup ran successfully.

Now deploy the SSO K8S manifests to start the new container and perform the upgrade at the same time.

```
haiku-kubectl apply -f deployments/sso.yml
```

Don't forget to push your changes to the `sso.yml` file or the changes will be reverted next time somebody apply-s. Once the changes are applied, the service will start. You can get a list of Pods and then observe the start logs with the following commands noting that you'll need to use the correct Pod name.

```
haiku-kubectl get pods
haiku-kubectl logs pods/keycloak-aaaaaaaaaa-bbbbb -f
```
