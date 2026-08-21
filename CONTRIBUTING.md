# Contributing

Ansible role that installs and configures beanstalkd on RHEL/CentOS and Debian/Ubuntu hosts.

## Development setup

See [AGENTS.md](AGENTS.md#commands) for how to verify a change — not repeated here.

## Opening a PR

Use this repo's PR template — link the ticket (Jira/Linear/an issue) and describe how the change was verified.

## Before you open a PR

- [ ] Ran the role against every affected distro on a real or scratch host (see `AGENTS.md#commands` — the bundled Vagrant fixture doesn't currently run)
- [ ] Docs (`README.md`/`AGENTS.md`) updated if this changes how the role is configured or used
