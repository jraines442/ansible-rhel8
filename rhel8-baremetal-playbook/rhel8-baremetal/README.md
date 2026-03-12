# RHEL 8 Baremetal Deployment Playbook

## Directory Structure

```
rhel8-baremetal/
├── ansible.cfg
├── site.yml                          # Main playbook entry point
├── inventory/
│   └── hosts.yml                     # Host inventory
├── vars/
│   └── main.yml                      # All variables (customize before running)
└── roles/
    ├── packages/                     # DNF package installation
    ├── storage/                      # gdisk + XFS + /data mount
    ├── networking/                   # Static routes on eno12399 & eno1409
    ├── domain_join/                  # adcli + sssd + krb5 + nsswitch
    │   └── templates/
    │       ├── krb5.conf.j2
    │       ├── sssd.conf.j2
    │       └── nsswitch.conf.j2
    ├── nfs/                          # 3 NFS exports
    │   └── templates/
    │       └── exports.j2
    └── directories/                  # /data/jtb + 20 subdirs
```

## Prerequisites

1. RHEL 8 host registered to Red Hat Subscription Manager
2. Ansible control node with `ansible-core >= 2.12`
3. Required collections:
   ```bash
   ansible-galaxy collection install ansible.posix community.general ansible.utils
   ```
4. Vault file for AD credentials:
   ```bash
   ansible-vault create group_vars/baremetal/vault.yml
   # Add: vault_ad_password: "YourSecurePassword"
   ```

## Usage

### Full deployment
```bash
ansible-playbook site.yml --vault-ask-pass
```

### Run only specific roles via tags
```bash
# Packages only
ansible-playbook site.yml --tags packages --vault-ask-pass

# Storage + directories
ansible-playbook site.yml --tags storage,directories

# Domain join only
ansible-playbook site.yml --tags domain,sssd --vault-ask-pass

# NFS only
ansible-playbook site.yml --tags nfs

# Networking routes only
ansible-playbook site.yml --tags networking
```

### Dry run (check mode)
```bash
ansible-playbook site.yml --check --diff --vault-ask-pass
```

## Key Variables to Customize (vars/main.yml)

| Variable | Default | Description |
|---|---|---|
| `ad_domain` | `corp.example.com` | Active Directory domain |
| `ad_realm` | `CORP.EXAMPLE.COM` | Kerberos realm (uppercase) |
| `ad_ou` | `OU=Linux Servers,...` | Computer OU in AD |
| `ad_admin_user` | `svc-linuxjoin` | AD join account |
| `data_disk` | `/dev/sda` | Disk for /data partition |
| `krb5_kdc_primary` | `dc01.corp.example.com` | Primary KDC |
| `eno12399_routes` | `172.16.10.0/24` + 2 more | Routes for eno12399 |
| `eno1409_routes` | `172.31.0.0/16` + 2 more | Routes for eno1409 |

## NFS Exports Created

| Path | Clients | Options |
|---|---|---|
| `/data/nfs/shared` | `10.0.10.0/24`, `10.0.20.0/24` | rw/ro, sync |
| `/data/nfs/backups` | `10.0.10.100` | rw, sync, no_root_squash |
| `/data/nfs/software` | `10.0.0.0/16` | ro, sync |

## /data/jtb Subdirectories Created (20 total)

`archives`, `audit-logs`, `backups`, `builds`, `cache`, `config-snapshots`,
`certs`, `deployments`, `exports`, `fleet-data`, `incoming`, `jobs`,
`keys`, `manifests`, `metrics`, `patches`, `reports`, `scripts`, `staging`, `tmp`

## Security Notes

- `sssd.conf` is deployed with **mode 0600** (required by sssd)
- AD join password is **never logged** (`no_log: true`)
- Store `vault_ad_password` in **ansible-vault** only
- `ad_gpo_access_control` defaults to `permissive` — change to `enforcing` after testing
