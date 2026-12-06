# Loki Server Config
An automated deployment of a basic Loki stack implementation for receiving and storing syslog messages from Fortinet devices.

This README contains mainly technical details.
## Maintaining the server
### Setting up a server from scratch
Want to set up a fresh server? 

Create a fresh Alma VM - name the main user "ansible". Update `server_config.yaml` with the sites you want to receive syslog messages from, as well as the other relevant info in `server_config.yaml`. Update inventory.yaml with the VM's IP/Domain Name. Run `deploy_config.yaml` with the `all` and `bootstrap` tags using the command below. You're done!
```bash
ansible-playbook -i inventory.yaml deploy_config.yaml --vault-password-file ./.vaultpassword --tags all,bootstrap --key-file path/to/ssh/key
```

### Restoring from backup
Backups contain only the `/opt/loki-data` directory (Grafana, Loki and Alloy data). The config in `/opt/loki-config` is not backed up, as it is generated from this repo by Ansible.

7 days of backups are kept locally on the VM in `/opt/loki-backups`. 30 days of backups (enforced via a bucket lifecycle rule) are stored in an S3 bucket called `example-loki-backups`. If restoring from the S3 bucket, download the backup file that you want with the following command (the S3 endpoint URL and backup credentials are in the Ansible Vault):
```bash
AWS_ACCESS_KEY_ID={ACCESS KEY ID} AWS_SECRET_ACCESS_KEY={SECRET ACCESS KEY} \
  aws s3 cp s3://example-loki-backups/loki_backup_{YYYY-MM-DD}.tar.gz . --endpoint-url https://{S3 ENDPOINT URL}
```
All of the commands below need to be run as root.

#### Restoring everything from scratch:
If this is a fresh server, or `/opt/loki-config` is missing, run `deploy_config.yaml` with the `all` and `bootstrap` tags first (see the Ansible subheading) so the config and folders exist.

Stop the stack:
```bash
cd /opt/loki-config && docker compose down
```
Remove the existing `/opt/loki-data` directory:
```bash
rm -rf /opt/loki-data
```
Unarchive the backup archive (this recreates `/opt/loki-data`, with the original file ownership preserved):
```bash
tar xfv loki_backup_{YYYY-MM-DD}.tar.gz -C /opt
```
Start the stack:
```bash
cd /opt/loki-config && docker compose up -d
[+] up 3/3
 ✔ Container loki-grafana-1 Started 0.2s
 ✔ Container loki-loki-1 Healthy    40.1s
 ✔ Container loki-alloy-1 Started   0.1s
```
#### Restoring only Grafana data:
Stop the stack as above, then unarchive just the Grafana folder to a scratch directory and swap it in:
```bash
mkdir /tmp/loki-restore
tar xfv loki_backup_{YYYY-MM-DD}.tar.gz -C /tmp/loki-restore loki-data/grafana
rm -rf /opt/loki-data/grafana
mv /tmp/loki-restore/loki-data/grafana /opt/loki-data/grafana
rm -rf /tmp/loki-restore
```
Then start the stack as above. The same approach works for the `loki` and `alloy` folders.

## Infrastructure explanation
### The Loki/Grafana/Alloy stack, and how we use them
#### Alloy
The log receiver and processor. For us, it receives the raw logs from the Fortinet devices - it has a unique syslog port open for each Fortinet device. It then adds some basic labels, and forwards the logs to Loki.

It also collects logs from services on the VM itself. (Including it's own!)
#### Loki
Receives the logs from Alloy, indexes them based on their labels, and stores them in object storage - in our case, Cloudflare R2.
#### Grafana
Allows for visualisation and searching of the logs. For us, this means dashboards for web filter violations, and some alerts for when web filters are violated.

### Our Implementation of the Stack
The VM runs the Loki/Grafana stack, plus an Alloy agent, in Docker containers provisioned by a `docker-compose.yaml` file in `/opt/loki-config`. All other configuration for the stack also lives in this directory. Data for each container is bind-mounted from its own folder in `/opt/loki-data` (`grafana`, `loki` and `alloy`). Loki stores logs in an S3 bucket.

The only other files that you need to worry about are a couple of shell scripts in `/usr/local/sbin` that manage iptables rules and daily backups, a custom service file in `/etc/systemd/system/docker-firewall-rules.service`, and a two crontab entries for the root user - one for the backup script, and one for certificate renewals using `certbot`. 

### Backups
Once a day at 3:15AM, a cronjob fires that tarballs up the `/opt/loki-data` directory and pushes it to an S3 bucket. It also saves 7 days worth of these tarballs to `/opt/loki-backups`. During the process of tarballing the directory, Grafana, Loki, and Alloy will be unavailable. No logs will be missed, as the Fortigates cache their logs and will send them in bulk when the server is next available.

### User permissions
A user called `ansible` should be created during the initial setup of the server. This user is used for ongoing management of the server. The user is password locked - it can only be logged in via SSH key. It has full passwordless `sudo` access, as provisioned by Azure. 

### Updates
`dnf-automatic` is used for automatic updates. It runs daily at 4AM, and installs all available updates, including kernel updates, rebooting if needed.

## Ansible
*All* configuration for the OS and Loki stack is done via an Ansible playbook, to make maintenance, disaster recovery, testing, and change management more straightforward. Before making a change to the live server (e.g. a new script, service, container, or similar) manually, please consider making the change via Ansible to prevent undocumented changes. The playbook is fully idempotent - running it 100 times produces the same effect as running them once. 

### 3rd Party Roles
Two essential roles (geerlingguy.certbot, exploide.dnf-automatic) are used. These roles are open-source, and regularly updated by their maintainers and contributors. They will need to be installed before you can run the playbooks:
```bash
ansible-galaxy install geerlingguy.certbot exploide.dnf-automatic
```

### Ansible Vault
The Vault password is stored as a secret in the repo for CI/CD. It can also be found in 1Password.
Ansible Vault contains:
- The SSH public key for the `ansible` user
- The Entra ID configuration for SSO in Grafana.
- Credentials for S3 buckets (backups, log data)
- Config for email.

### Deploy Config Playbook
`deploy_config.yaml` sets up the VM from scratch and also deploys the latest config. It runs on new commits to the `main` branch.

Two tasks are tagged `bootstrap` and are skipped unless asked for: a full upgrade of all packages, and a reboot if one is required. After the initial setup, dnf-automatic takes care of updates and reboots, so these should only be needed when setting up a new server.

#### Setting up a new server:
```bash
ansible-playbook -i inventory.yaml deploy_config.yaml --vault-password-file ./.vaultpassword --tags all,bootstrap --key-file path/to/ssh/key
```
Each role is also tagged (`base`, `certbot`, `dnf-automatic`, `docker`, `loki`, and `cleanup`), so you can deploy just part of the config, e.g. `--tags loki` to only deploy the Loki stack.
