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

## Sirepo docker runner multiple hosts

First [setup full stack](https://github.com/radiasoft/sirepo/wiki/Development#full-stack-development)
with a local docker daemon and make sure it works. The following assumes
localhost.localdomain is a valid host to use.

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

On v3 (master) as vagrant:

```sh
rsconf host init-docker-registry v.radia.run
rsconf build
sudo bash -l -c rsc
(cd run/srv/host/v.radia.run; tar cf - etc/exports.d root/.docker srv/sirepo/docker_tls etc/docker/certs.d etc/pki) > v.tar
scp v.tar v.radia.run:
```


On v.radia.run as root:

```sh
dnf install -y nfs-utils
cd /
tar xpf ~vagrant/v.tar
cp -a /srv/sirepo/docker_tls /home/vagrant/src/radiasoft/sirepo/run
rm -rf /srv/sirepo
systemctl restart nfs-server
update-ca-trust
systemctl restart docker
sudo install -o vagrant -g vagrant -m 600 /root/.docker/config.json /home/vagrant/.docker
```

On v4 and v5 as root:

```sh
rsc
```

On v as vagrant:

```sh
docker pull v3.radia.run:5000/radiasoft/sirepo:dev
PYKERN_PKDEBUG_CONTROL=runner \
    SIREPO_MPI_CORES=4 SIREPO_RUNNER_DOCKER_HOSTS=localhost.localdomain:v4.radia.run:v5.radia.run \
    SIREPO_RUNNER_DOCKER_IMAGE=v3.radia.run:5000/radiasoft/sirepo:dev \
    SIREPO_RUNNER_DOCKER_TLS_DIR=$PWD/run/docker_tls \
    SIREPO_RUNNER_JOB_CLASS=Docker sirepo service http
```

## Sirepo debugging

When configured with RSConf, you will have files in `/src/sirepo`.

* `env` - contains environment variables. You can add
  PYKERN_PKDEBUG_CONTROL=. to turn on all real-time tracing
* `start` - how container is run. You can add
  `-v /srv/sirepo/sirepo:/home/vagrant/.pyenv/versions/py2/lib/python2.7/site-packages/sirepo`
  to have a local copy of sirepo that is persistent outside the container
  to debug. You can make the copy by running `docker exec -it sirepo bash` and
  `cp -a /home/vagrant/.pyenv/versions/py2/lib/python2.7/site-packages/sirepo /srv/sirepo`.
* `uswgi.yml` and `uwsgi.py` are created from `sirepo/package_data/uwsgi.*.jinja` at
  container start so you need to modify those.
