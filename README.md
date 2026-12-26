# Linux Fleet Management using Ansible and Datadog

Infrastructure automation and observability lab on **Rocky Linux / RHEL** using **Ansible**, **AWS Secrets Manager** and **Datadog**.

## Architecture Diagram 

<img width="1536" height="1024" alt="rocky-ansible-datadog-architecture-final" src="https://github.com/user-attachments/assets/f688d098-6073-40ce-a27c-6008337b1869" />

## Datadog Observabilty (Dashboard Overview)

<img width="1024" height="1048" alt="unnamed" src="https://github.com/user-attachments/assets/0e6fd09d-732f-478f-825a-070504e1386b" />


---

## Repository Structure

| File | Purpose |
| :--- | :--- |
| `ansible.cfg` | Sets default inventory (`./inventory.ini`) and disables SSH host key checking (`host_key_checking = False`). |
| `inventory.ini` | Defines `linux_servers` (`app` at `10.0.2.133`, `db` at `10.0.2.150`), `controller` (`ansible-controller` via `local` connection), and `ansible_user=rocky`. |
| `playbook01.yml` | Provisions application stack: Nginx on `linux_servers`, Git & Docker CE on `app`, and PostgreSQL server on `db`. |
| `datadog.yml` | Retrieves the Datadog API key from AWS Secrets Manager (`datadog/agent` in `us-east-1`) and installs/starts Datadog Agent 7 (`us5.datadoghq.com`) across `all` hosts. |
| `screenshots/` | Lab execution and verification screenshots documented below. |

---

## Lab Walkthrough & Screenshots

### 1. Provisioning Application Stack (`playbook01.yml`)

`playbook01.yml` configures the target nodes in three plays:
1. **Install Nginx on all servers** (`hosts: linux_servers`): installs, starts, and enables `nginx`.
2. **Install Git and Docker on app server** (`hosts: app`): adds the Docker CE repository, installs `git` and `docker-ce`, and starts/enables `docker`.
3. **Install PostgreSQL on private DB server** (`hosts: db`): installs `postgresql-server`, initializes the database (`postgresql-setup --initdb`), and starts/enables `postgresql`.

Syntax check and playbook execution:

```bash
ansible-playbook playbook01.yml --syntax-check
ansible-playbook playbook01.yml
```

![Playbook01 execution output showing Nginx and Docker installation](screenshots/04-playbook01-nginx-docker.png)

---

### 2. Deploying Datadog Agent via AWS Secrets Manager (`datadog.yml`)

`datadog.yml` runs in two plays:
1. **Retrieve Datadog API key** (`hosts: localhost`): fetches the `api_key` JSON field from AWS Secrets Manager (`--secret-id datadog/agent`, `--region us-east-1`) with `no_log: true` and stores it as an Ansible fact.
2. **Install Datadog Agent** (`hosts: all`): installs Datadog Agent 7 targeting `us5.datadoghq.com`, enables and starts `datadog-agent`, and verifies the service status.

Syntax check and playbook execution:

```bash
ansible-playbook -i inventory.ini datadog.yml --syntax-check
ansible-playbook -i inventory.ini datadog.yml
```

![Datadog playbook syntax check, AWS Secrets Manager retrieval, and Agent 7 installation](screenshots/01-datadog-playbook-start.png)

After the playbook finishes, `PLAY RECAP` confirms `failed=0` across `ansible-controller(local)`, `rhel-node-01` and `rhel-node-02`. 
An ad-hoc Ansible command confirms `datadog-agent` is `active` on all hosts:

```bash
ansible all -i inventory.ini -m command -a "systemctl is-active datadog-agent" -b
```

![Datadog playbook recap and ad-hoc systemctl verification](screenshots/02-datadog-playbook-recap-and-verify.png)

---

### 3. Datadog Hosts Verification

All three AWS EC2 instances (`i-0a2607ef3cd054429`, `i-0bb4fd710e30ecd03`, and `i-00ca1417444222bf8`) report into the Datadog **Hosts** dashboard with the AWS, Linux, and Datadog Agent integrations active.

![Datadog Hosts dashboard showing all 3 monitored EC2 instances](screenshots/03-datadog-hosts-dashboard.png)

---

### 4. Datadog Monitors & Alerting

Three infrastructure monitors are configured in Datadog for all hosts:
- **High CPU User Time - All Hosts**
- **Low Available Memory - All Hosts**
- **High Disk Utilization - All Hosts**

![Datadog Monitors list showing 3 active monitors in OK state](screenshots/05-datadog-monitors.png)

Alerting was tested on `host:i-00ca1417444222bf8`, confirming both **Warn** and **Recovered** email notifications from Datadog Alerting for High CPU User Time and Low Available Memory:

![Datadog Alerting email notifications showing Warn and Recovered alerts](screenshots/06-datadog-email-alerts.png)

---
This is an improved version of my previous projects

[Previous Project Repository 1](https://github.com/mayursureshnair/ansible.git)

[Previous Project Repository 2](https://github.com/mayursureshnair/datadog-ec2-monitoring.git)
