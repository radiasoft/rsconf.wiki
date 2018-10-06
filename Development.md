# Development

To configure the initial master in Vagrant on a Mac or a Linux development environment:

```sh
mkdir ~/v3
cd ~/v3
radia_run vagrant-rsconf-dev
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
build_push= build_docker_registry=$(hostname -f):5000 radia_run container-build
docker push 'v3.radia.run:5000/radiasoft/sirepo:dev' | cat
```

On workers, you'll need to do this manually:

```sh
docker pull v3.radia.run:5000/radiasoft/sirepo:dev
```

## Sirepo docker runner debugging

The docker runner requires some special setup. You should add this to your run/db/000.yml (not .jinja):

```yml
    v.radia.run:
      nfs_server:
        exports:
          /home/vagrant/src/radiasoft/sirepo/run/user: [ 10.10.10.0/24 ]
      rsconf_db:
        components: [ sirepo, nfs_server ]
      sirepo:
        docker_hosts: [ v4.radia.run, v5.radia.run ]
```

For v4 and v5 (both):

```yml
      nfs_client:
        mounts:
          v4.radia.run:
            - /srv/sirepo/db/user
```

On v3 (master);

```sh
rsconf build
(cd run/srv/host/v.radia.run; tar cf - etc/exports.d srv/sirepo/docker_tls) > v.tar
scp v.tar v.radia.run:
```

On v.radia.run (fedora) as vagrant:

```sh
radia_run redhat-docker
```

On v.radia.run as root:

```sh
dnf install -y nfs-utils
cd /
tar xpf ~vagrant/v.tar
mv /srv/sirepo/docker_tls ~vagrant/src/radiasoft/sirepo/run
systemctl restart nfs-server
```

On v4 and v5 as root:

```sh
rsc
```

On v as vagrant:

```sh
export SIREPO_MPI_CORES=4 SIREPO_RUNNER_DOCKER_HOSTS=v4.radia.run:v5.radia.run
export SIREPO_RUNNER_DOCKER_IMAGE=v3.radia.run:5000/radiasoft/sirepo:dev
export SIREPO_RUNNER_DOCKER_TLS_DIR=$PWD/run/docker_tls
SIREPO_RUNNER_JOB_CLASS=Docker sirepo service http
```
