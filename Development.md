# Development

To configure the initial master in Vagrant on a Mac or a Linux development environment:

```sh
mkdir ~/v3
cd ~/v3
radia_run vagrant-rsconf-dev master
vssh
bivio_pyenv_2
set -euo pipefail
sudo yum install -y nginx
mkdir -p ~/src/radiasoft
cd ~/src/radiasoft
gcl download
gcl containers
gcl pykern
cd pykern
pip install -e .
cd ..
gcl rsconf
cd rsconf
pip install -e .
mkdir -p rpm
cd rpm
curl -S -s -L -O https://depot.radiasoft.org/foss/bivio-perl-dev.rpm
curl -S -s -L -O https://depot.radiasoft.org/foss/perl-Bivio-dev.rpm
rpm -qp *.rpm
cd ..
rsconf build
```

On the master as root:

```bash
sudo su -
export install_channel=dev install_server=file:///home/vagrant/src/radiasoft/rsconf/run/srv
curl "$install_server/index.html" | bash -s rsconf.sh "$(hostname -f)" setup_dev
exit
exit
vagrant reload
vssh
sudo su -
export install_channel=dev install_server=file:///home/vagrant/src/radiasoft/rsconf/run/srv
curl "$install_server/index.html" | bash -s rsconf.sh "$(hostname -f)" setup_dev
usermod -aG docker vagrant
exit
exit
```

On the master as dev user:

```bash
# so usermod takes effect
logout
vssh
cd ~/src/radiasoft/rsconf
bash run/nginx/start.sh &
export install_channel=dev install_server=http://v3.radia.run:2916
cd ~/src/biviosoftware
gcl rpm-perl
gcl container-perl
cd container-perl
radia_run container-build
cd ~/src/radiasoft/rsconf
export rpm_perl_install_dir=$PWD/rpm
radia_run biviosoftware/rpm-perl bivio-perl
radia_run biviosoftware/rpm-perl Bivio
radia_run biviosoftware/rpm-perl BivioOrg
```

On the client, create a test.sh file and run it:

```bash
mkdir ~/v4
cd ~/v4
cat > test.sh <<'END'
#!/bin/bash
. ~/.bashrc
set -euxo pipefail
export install_server=http://v3.radia.run:2916 install_channel=dev
radia_run vagrant-rsconf-dev
vssh sudo su - <<EOF
export install_channel=dev install_server="$install_server"
# fails because of reboot
curl "$install_server" | bash -s rsconf.sh "$(hostname -f)" setup_dev || true
EOF
vagrant reload
vssh sudo su - <<EOF
set -e -x
export install_channel=$install_channel install_server=$install_server
curl "$install_server" | bash -s rsconf.sh "$(hostname -f)" setup_dev
EOF
END
bash test.sh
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
