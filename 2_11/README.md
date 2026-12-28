# 2.11 Containerized dev environment for my website

I containerized the development environment of my personal site, https://github.com/khkhiu/khkhiu.github.io, where I publish HPC write-ups. It is built with Sphinx, the Furo theme and MyST for Markdown posts.

## What I did

- `Dockerfile.dev` installs Sphinx, Furo, MyST and sphinx-autobuild, so the only thing needed on the host is Docker.
- `docker-compose.yaml` builds the image, publishes port 8000 and bind mounts the repository into the container.
- sphinx-autobuild watches the source files. When I save a post, it rebuilds the site and refreshes the browser.
- The container runs as my own user, so files it creates in the repository are not owned by root.

The files here are copies. They are meant to be run from the root of the website repository.

## How to use it

```bash
docker compose up --build
```

Then open http://localhost:8000 and edit the files in `docs/source`.

## What is easier now

- I can preview the site on any machine with Docker, without installing Python or Sphinx.
- I see changes in the browser as soon as I save, instead of requriing manual rebuilds.


