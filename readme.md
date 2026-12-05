# Ladybird Browser for Docker

This repository contains files for packaging Ladybird Browser Alpha ([ladybirdbrowser/ladybird](https://github.com/ladybirdbrowser/ladybird)) into a Docker container using LinuxServer.io's base system.

This repository is replicated on:
- GitWorkshop: https://gitworkshop.dev/littlebitstudios.com/docker-ladybird
- GitHub: https://github.com/littlebitstudios/docker-ladybird

**This repository is managed by ngit. The only reason the .agents and .claude folders exist is to contain the ngit skill in case coding agents come across this repository.** If you want to contribute, you can send your PR or issue to GitHub anyway; I will sync any changes with ngit so they appear on GitWorkshop.

## Run with SealSkin

This container is built on the Selkies base image, including compatiblility with SealSkin (https://sealskin.app), a multi-session manager that runs Selkies containers.

At https://github.com/littlebitstudios/sealskin-apps is a SealSkin app registry containing all Selkies apps packaged by LittleBit Studios.

## Running the image

The published image is available at `ghcr.io/littlebitstudios/docker-ladybird:master`. Image tags follow source branches, so `:master` tracks the current image built from this repository's `master` branch and may change over time. There are no versioned release tags.

A scheduled GitHub Actions workflow checks the Ladybird apt repository hourly. When the `ladybird` package version changes, it dispatches a rebuild. The build records the version in `ladybird-version` only after it succeeds, so a failed build is retried on the next check instead of being skipped, and `:master` follows new Ladybird releases without needing a manual commit.

GitHub's `schedule` trigger is best-effort and can drop runs, so the workflow also accepts `workflow_dispatch` and `repository_dispatch`. For reliable checks, see [contrib/external-trigger](contrib/external-trigger/README.md).

```sh
# podman works too, bind mounts might need an SELinux qualifier if SELinux is present
docker run -d \
  --name=ladybird \
  --shm-size=1gb \
  -p 3001:3001 \
  -v ./config:/config \
  --restart unless-stopped \
  ghcr.io/littlebitstudios/docker-ladybird:master
```

Then open `https://localhost:3001` in a browser and accept the self-signed certificate warning. The `./config` mount persists configuration across container recreations (you can also use a named volume). If you need to lock the image to a specific build, pin the digest rather than relying on the mutable `:master` tag.

To build and run the image locally instead:

```sh
docker build -t localhost/ladybird .

docker run --rm -it \
  --shm-size=1gb \
  -p 3001:3001 \
  localhost/ladybird
```

## Process

The Dockerfile pulls Ladybird's repository information and installs using apt (which is why the Ubuntu Resolute version of the LSIO base system is used). All features in the published Ladybird Alpha are retained, including the feedback system. If you see problems that seem like they come from Ladybird, use the feedback button in Ladybird rather than complaining to me or LSIO.

## Credits

- The scaffolding files (Dockerfile, files under root/defaults) are based on the work of LinuxServer.io (LSIO) published in their documentation: https://docs.linuxserver.io/selkies/developer-guide/building-images/.
- Because the work here is based on LSIO's work, this repository is licensed under the GNU GPL 3.0 following the conventions of LSIO's repositories including [linuxserver/docker-baseimage-selkies](https://github.com/linuxserver/docker-baseimage-selkies).
- Ladybird Browser uses a BSD 2 Clause license. This Docker container packages Ladybird's official binaries from their official Debian/Ubuntu repository.