<!--
SPDX-FileCopyrightText: 2025 Alexander Anisimov

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Remnawave Subscription

This is an [Ansible](https://www.ansible.com/) role which installs [Remnawave Subscription](https://yourls.org) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Remnawave Subscription is a set of PHP scripts that will allow you to run Your Own URL Shortener, on your server.

See the project's [documentation](https://remna.st.org/docs) to learn what Remnawave Subscription does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Remnawave Subscription with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# remnawave_subscription                                               #
#                                                                      #
########################################################################

remnawave_subscription_enabled: true

########################################################################
#                                                                      #
# /remnawave_subscription                                              #
#                                                                      #
########################################################################
```

### Set the hostname

To enable Remnawave Subscription you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
remnawave_subscription_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

**Note**: hosting Remnawave Subscription under a subpath (by configuring the `remnawave_subscription_path_prefix` variable) does not seem to be possible due to Remnawave's technical limitations.

### Set the title and description

It is optional, but if you want to change title and description of web page you can specify them like here.

```yaml
remnawave_subscription_meta_title: Subscription Title
remnawave_subscription_meta_description: Subscription Description
```

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Remnawave Subscription's UI is available at the specified hostname such as `sub.example.com`.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu yourls` (or how you/your playbook named the service, e.g. `mash-yourls`).
