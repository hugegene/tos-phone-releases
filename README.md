# tos-phone releases

This repository holds only the built programs of **tos-phone**, which shows the agents running in your
[tos](https://github.com/hugegene/termos) sessions on your phone. Its source isn't here.

Install or update it on Linux (x86_64 or arm64) or a Mac with Apple Silicon:

```bash
curl -fsSL https://tos-phone-site.jieeo.workers.dev/install.sh | sh
```

Each release has one archive per system, `tos-phone-<target>.tar.gz`, with its SHA-256 checksum in
`tos-phone-<target>.tar.gz.sha256`. The install script checks it before installing.

tos-phone needs a licence key to connect: without one, the program does nothing.
