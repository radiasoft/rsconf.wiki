# RSConf

RSConf is a policy-rich configuration management system with a very specific set
of goals:

* High-level opinions baked in (CentOS 7, docker started via systemd, etc.)
* Fail fast, atomically with debuggable context
* Configure in as few YAML files as feasible or as many as you like
* Program in programming languages (not YAML or Jinja)
* Build everything on the master first and download with Curl/Bash
* The master holds a copy of all configuration for the clients
* Manage secrets automatically and persistently
* Default mode is pull from client; master push via ssh (if desired, but not required)
* Just a configurator, not a remote execution engine (that's what ssh is for)
* Single master serving dev/alpha/beta/prod channels (stages)
* Updates to files, container images, etc. cause server restarts in proper order
* Zero-config: just need bash and curl
* Server requirements minimal: nginx and python
* Can operate serverless so master can be bootstraped using curl file://

These goals are different from Ansible, Salt, and other configuration
management systems. We discuss our issues with
[Ansible](https://github.com/radiasoft/devops/wiki/Ansible) and
[Salt](https://github.com/radiasoft/devops/wiki/Salt) in our
[DevOps Wiki](https://github.com/radiasoft/devops/wiki).

## Simple Mode of Operation

The master is a simple file server. The is a tree of public files, and
each client has its private tree, which mirrors its file system, that is,
`/etc/motd` is accessible via `/host/`_hostname_`/etc/motd`.

## Fail Fast, atomically

RSC
RSConf either builds all machine configuration or it fails. When a build
fail
prior state is left in place. With Salt, Ansible, and other systems
like them, the generation often happens on demand half on the server
