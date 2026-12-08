# homelab

A Proxmox and NixOS based homelab.
Uses my two other projects:
- [SSH Ready NixOS Container for Proxmox](https://github.com/conlanmah/nixos-proxmox-ct)
- [Terraform and NixOS Orchestration Tool]()

# TODO

- [ ] Proxmox Backup
	- [x] pbs server created
	- [x] Add guest agent
	- [ ] Create backup schedule
	- [ ] Back up nfs shares
	- [ ] Create retention schedule
	- [ ] Verify backup
- [ ] Remote storage
- [ ] Make nix vm terraform module
- [ ] Karakeep
	- [ ] base install
	- [ ] secrets, storage
	- [ ] ollama
	- [ ] floccus?
- [x] Tailscale
- [x] Local DNS
	- [x] ns1
	- [x] ns2
- [x] Upgrade to NixOS 26.05
~~- [ ] Import Immich to terraform~~
- [x] Wireguard on RPi
	- [ ] ~~Create deploy/builder flake that manages signing~~
	- [ ] ~~Update the initial image to trust the signing key
	- [x] Remote deploy first configuration
	- [x] Wireguard Config
- [x] Re-plan how to share storage from T330
- [x] Build out T330 config, NFS on ZFS
	- [x] Add Linux ISO's dataset
- [x] Test Harddrives
- [x] Install T330
- [x] Add Proxmox Nodes to cluster
- [x] Research and get/build a UPS
	- [ ] Configure nut-client
- [x] Reorganize physical devices
	- [x] Add cables for second NAT on mini's 
- [x] Update Diagrams
- [x] Immich
	- [x] Create nfs share
		- [x] ensure zfs auto snapshot
	- [x] Fine tune settings
- [x] Set up everforest host
	- [x] Research how Proxmox backup works
- [x] Fix IP Addresses
	- [x] Switch
	- [x] wg pi
	- [x] Data server
	- [x] Cluster Nodes
- [x] Deployer flake
	- [x] MVP for running terraform and nixos together
	~~- [ ] nixos-rebuild wrapper, use nh probably~~
	~~- [ ] direnv prolly~~
	~~- [ ] determine if terraform integration is better now for addressing~~
	- [ ] secrets management
	~~- [ ] dedicated builder host?~~
		~~- [ ] where to put the base nix image?~~
	- [x] Working Terraform Configuration
	- [x] Terraform Module for containers
		- [ ] Terraform state management
- [x] Split proxmox lxc flake and deployer tool into separate repos

Large Steps:
- [ ] Borg Backup or Proxmox Backup
- [ ] Global DNS
- [ ] Modularize or use Dendritic
- [ ] DDNS
- [ ] Extended Internet Access
	- [ ] Reverse Proxy (nginx or traefik) or
	- [ ] DMZ
- [ ] Terraform for Proxmox
- [ ] IP fabric?
- [ ] Directory Services/SSO
	- [ ] Kerberos?
	- [ ] LDAP?
	- [ ] Authentik seems like the best
- [ ] Paperless NGX
- [ ] Find My Device
- [ ] Dashboard/Reporting
	- [ ] Gafana, Uptime Kuma?
	- [ ] Easy monitor for SMART
- [ ] Homepage app?
- [ ] RSS reader, mini flux
- [ ] git remote, code berg or something
- [ ] rclone?
- [ ] NTP?
- [ ] Music hosting recommended by O
- [ ] Redo EVERYTHING once the proxmox-nixos project matures and stabilizes


Remote file storage use cases:
- Transfer files between phone and computer
- access offline
- syncing obsidian repository
- redundancy
- Easy access on new devices
- Sort and access media for video editing
- Potential solutions
	- syncthing
	- seafile
	- nextcloud
	- copy party
	- rclone + round sync

Secure public access:
- DMZ resources:
	- DNS
	- immich?
