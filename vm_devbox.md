### Virsh commands
```
virsh list --all # list all machines
virsh domstate <name> # state
virsh dominfo <name> # basic info
virsh domifaddr <name> # networking info
virsh edit <name> # edit configuration, useful to see full configuration (e.g., mem and cpu)
virsh start <name>
virsh shutdown <name>
virsh destroy <name>
```