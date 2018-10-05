# Development

To configure the initial master in Vagrant on a Mac or a Linux development environment:

```sh
mkdir ~/v3
cd ~/v3
radia_run vagrant-rsconf-dev master
```

You might also want to [build-perl-rpms.sh](https://github.com/radiasoft/rsconf/blob/master/build-perl-rpms.sh).

On the client, create a test.sh file and run it:

```bash
mkdir ~/v4
cd ~/v4
radia_run vagrant-rsconf-dev
```

Once installed, you can just do:

```bash
cd ~/v4
vssh
sudo su -
rsc
```

The alias `rsc` will use the `$install_server` set on the initial install.

You'll need to destroy manually.

## Docker Registry

When working on sirepo, it helps to have a local registry, which can be configured
on the master, but you'll also need to:

```sh
sudo cat /root/.docker/config.json > ~/.docker/config.json
cd ~/src/radiasoft/sirepo
build_is_public= build_push=1 build_docker_registry=$(hostname -f):5000 radia_run container-build
```
