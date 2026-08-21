# ansible-role-beanstalkd

Ansible role that installs and configures [beanstalkd](https://beanstalkd.github.io/), a lightweight work-queue daemon, on RHEL/CentOS and Debian/Ubuntu hosts.

Developed against CentOS 6/7, Ubuntu 12.04/14.04, Debian 6.4/7.4, and RHEL.

See [AGENTS.md](AGENTS.md) for how the role is structured and how to test a change.

## Installation

Add the role to your playbook's `requirements.yml`, or vendor it directly under `roles/`, then include it in a play:

```yaml
- hosts: all
  roles:
    - ansible-role-beanstalkd
```

## Role variables

Defaults live in `defaults/main.yml`:

```yaml
# basic preferences
beanstalkd_user: beanstalkd
beanstalkd_port: 11300
beanstalkd_address: 0.0.0.0
beanstalkd_job_size: 65535

# setup persistence and binlog
beanstalkd_binlog: yes
beanstalkd_binlog_dir: /var/lib/beanstalkd/binlog
beanstalkd_binlog_sync: 0
beanstalkd_binlog_size: 10485760
```

The original maintainer noted that `beanstalkd_binlog_dir` didn't appear to work on Ubuntu. `templates/beanstalkd.ubuntu` does render it, but — unlike the CentOS templates — it has no `{% if beanstalkd_binlog %}` guard, so `beanstalkd_binlog: no` has no effect there: binlog storage is always configured on Ubuntu regardless of that variable.

## Local testing

This role has no CI or automated test suite, and the bundled Vagrant fixture (`vagrant up <box>`, applying `playbook.yml`) currently fails against a modern Ansible install — see [AGENTS.md](AGENTS.md#commands) for why and how to verify a change in the meantime.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
