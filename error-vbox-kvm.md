# Aula4 no funciona VBOX

## Error

```shell
VBoxManage: error: VirtualBox can't operate in VMX root mode. 
Please disable the KVM kernel extension, 
recompile your kernel and reboot (VERR_VMX_IN_VMX_ROOT_MODE)

```

## Solució: 
Desactivar KVM amb una blacklist
 
* `sudo vim /etc/modprobe.d/blacklist.conf`

```shell
blacklist kvm-intel
blacklist kvm-amd
blacklist kvm
```

* `update-initramfs -u -kall`
* `reboot`