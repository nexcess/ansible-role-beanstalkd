# ansible-role-beanstalkd

Ansible role that installs and configures [beanstalkd](https://beanstalkd.github.io/), a lightweight work-queue daemon, on RHEL/CentOS and Debian/Ubuntu hosts.

## Architecture in a paragraph

Each Linux distribution family ships beanstalkd differently — package name, config file location, and service manager all vary — so this role exists to hide those differences behind one set of variables. `tasks/main.yml` creates the service user, then dispatches by `ansible_distribution` to `redhat.yml` (which further branches on version into `centos6.yml` or `centos7.yml`) or `debian.yml`. Each OS-specific task file installs the package (`yum`/`apt`, or a version-pinned RPM for CentOS 7), renders one OS-specific config/service template from `templates/`, and conditionally restarts beanstalkd based on whether the templates changed. `handlers/main.yml` defines start/restart handlers, but no task calls `notify` — restarts happen through the inline conditional tasks instead, not the handlers. The role has no dependencies (`meta/main.yml`) and isn't consumed by any playbook in this repo beyond the Vagrant test fixture.

## File map

```
ansible-role-beanstalkd/
├── defaults/
│   └── main.yml           # role variables and their defaults (user, port, job size, binlog)
├── handlers/
│   └── main.yml           # start/restart handlers — defined but unused (no task notifies them)
├── meta/
│   └── main.yml           # Galaxy metadata: supported platforms, categories, no dependencies
├── tasks/
│   ├── main.yml            # entry point: creates the beanstalkd user, dispatches by OS family
│   ├── redhat.yml          # dispatches to centos6.yml or centos7.yml by ansible_distribution_version
│   ├── centos6.yml         # EPEL + yum install, init.d service, /etc/sysconfig config
│   ├── centos7.yml         # yum install from a version-pinned CentOS koji RPM, systemd unit
│   └── debian.yml          # apt install, /etc/default config
├── templates/
│   ├── beanstalkd          # /etc/sysconfig config (CentOS 7)
│   ├── beanstalkd.centos6  # /etc/sysconfig config (CentOS 6)
│   ├── beanstalkd.ubuntu   # /etc/default config (Debian/Ubuntu)
│   ├── beanstalkd.init     # SysV init script (CentOS 6)
│   └── beanstalkd.service  # systemd unit (CentOS 7)
├── playbook.yml            # applies this role to `all` hosts — used only by the Vagrant fixture
└── Vagrantfile             # multi-box VM definitions for manual testing
```

## Commands

No CI, lint config, or automated test harness exists in this repo, and the bundled `playbook.yml`/`Vagrantfile` fixture doesn't currently run: `playbook.yml` uses the `sudo:` play attribute, which current Ansible rejects (`'sudo' is not a valid attribute for a Play`), and its `roles:` entry names the role `rossedman.beanstalkd` rather than this checkout — `ansible-playbook playbook.yml --syntax-check` fails on a current Ansible install before either issue is fixed. Until `playbook.yml` is updated (replace `sudo: true` with `become: true`, and point `roles:` at this checkout), verify a change by applying `tasks/main.yml` to a real or scratch host through your own playbook.

## Conventions

- Add new distro support by creating a `tasks/<distro>.yml` file and adding a dispatch branch in `tasks/main.yml` (or `tasks/redhat.yml` for a RHEL-family version split), following the existing install → template → enable/restart shape.
- Each OS branch owns its own config template and service-management file; don't share templates across distros even when the rendered content looks similar (see `beanstalkd` vs `beanstalkd.centos6`).
- `centos6.yml` and `debian.yml` gate their restart task on `service_updated.changed`, a variable only `centos7.yml` registers; `debian.yml`'s condition also references `startup_updated`, which no task in the repo registers — check this before copying that pattern to a new distro branch.

## See also

- [README.md](README.md) — usage and variable reference for role consumers
