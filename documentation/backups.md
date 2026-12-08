
# Proxmox Backup 

VM on Everforest with External USB HDD
- Passthrough block device, not USB
	- Use diskbyid, apparently the letters can change for sdx
- Do not mount on Proxmox host
- use 'Removable Datastore'
- Watch for unmount causing writes to OS disk
- Don't back up pbs itself

Passthrough commands:
```bash
qm set 110 -scsi2 /dev/disk/by-id/usb-Seagate_Expansion_HDD_00000000NT17HNDT-0:0
update VM 110: -scsi2 /dev/disk/by-id/usb-Seagate_Expansion_HDD_00000000NT17HNDT-0:0
```

# Back Blaze