# Circles homeserver setup guide

## Overview

This guide is intended for users who want to setup a Circles compatible homeserver. If you don't want to setup your own homeserver, as of the moment the matrix.org homeserver is compatible for users who use the Circles iOS app. Unfortunately the Circles Android app is not compatible logging into matrix.org accounts as of this moment. Regardless though, there is no guarantee if in the future things will break, and the best chance of stability is hosting your own using component versions the application was tested on during development.

## Prerequisites

This guide assumes some technical experience, as you will be using Linux, Docker, and Ansible. You will also need to have a domain name for the server.

The best place to get started for documentation on setting up a Matrix homeserver setup can be found at https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/README.md. Circles uses its own fork of the `matrix-docker-ansible-deploy` repo, containing some minor modifications.

The guide will focus mostly on the Circle's specific additions and related server configuration.

## Quickstart
0. Ensure you have your DNS records configured to point to your server. At least two A records `example.com` and `matrix.example.com` if your domain is `example.com`. Optionally can configure records for Grafana monitoring (`stats.example.com`) or Element client (`element.example.com`) if you choose to enable it in your inventory file.

    For reference the server environment used for this guide is Ubuntu 24.04 on a 4 vCPU / 8 GB RAM virtual machine.

    Also assumed you setup your computer running Ansible and server with the necessary prerequisites: https://github.com/circles-project/matrix-docker-ansible-deploy/blob/swiclops/docs/prerequisites.md

1. Clone our setup repo and perform initial setup: https://github.com/circles-project/matrix-docker-ansible-deploy/tree/swiclops

```sh
git clone git@github.com:circles-project/matrix-docker-ansible-deploy.git
cd matrix-docker-ansible-deploy/
git checkout swiclops
mkdir inventory
cp examples/hosts inventory/hosts
mkdir -p inventory/host_vars/matrix.YOUR_DOMAIN
cp examples/circles_vars.yml inventory/host_vars/matrix.YOUR_DOMAIN/vars.yml
```

2. Modify your hosts file to point to your server as described in the comments of the hosts file:
```
[matrix_servers]
matrix.<your-domain> ansible_host=<your-server's external IP address> ansible_ssh_user=root
```

3. Configure your server vars, at least updating the following entries:
* `matrix_domain: example.com`
* `matrix_homeserver_generic_secret_key: 'YOUR_SECRET_KEY'`
* `devture_traefik_config_certificatesResolvers_acme_email: 'YOUR_EMAIL'`
* `devture_postgres_connection_password: 'YOUR_PG_PASSWORD'`
* `auth_shared_secret: 'YOUR_AUTH_SHARED_SECRET'`
* `keydb_connection_password: 'YOUR_KEYDB_PASSWORD'`
* `devture_traefik_dashboard_basicauth_password: 'YOUR_TRAEFIK_DASHBOARD_PASSWORD'`
* `grafana_default_admin_password: 'YOUR_GRAFANA_PASSWORD'`
* `matrix_swiclops_matrix_password: 'YOUR_SWICLOPS_MATRIX_PASSWORD'`
* `matrix_swiclops_postgres_password: 'YOUR_SWICLOPS_POSTGRES_PASSWORD'`
* `matrix_swiclops_bsspeke_oprf_secret: 'YOUR_BSSPEKE_OPRF_SECRET'`
* `matrix_user_creator_users_additional: username: "admin", initial_password: 'YOUR_ADMIN_USER_PASSWORD'`

If desired you can encrypt your secrets using [Ansible vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html).

There are other services in the example configuration file that have been disabled to simplify initial setup, such as email service, push notification gateway, etc... ('Disabled for example configuration' sections). You may choose to re-enable if desired and populate the missing fields if you choose to use such services (see respective component documentation for additional guidance).

4. Run Ansible setup:
```
just roles
just setup-all
```

5. Registering users:

Currently you cannot choose your homeserver to register on when using the Circles apps. In order to register users you must register them yourself manually:

In the `examples` directory, you will find `users.csv` with on example user entry. Add as many users you wish to register.

The run the following in the `examples` directory:
```
sudo docker pull ghcr.io/michael-hollister/matrix-locust/circles:latest
docker run --rm -it -w /usr/src/app --entrypoint='ash' --mount type=bind,source="$(pwd)/users.csv",target=/usr/src/app/users.csv ghcr.io/michael-hollister/matrix-locust/circles:latest
locust -f matrix_locust/users/circlesuser.py --headless --host https://matrix.YOUR_DOMAIN --users 1 --spawn-rate 1 --run-time 10s
```

If the registered user is using Circles iOS, then you are done. If the user is using Circles Android, then additional steps are required.

    a. Visit `https://element.example.com/` (if your domain is `example.com`) and login to the registered user account
    b. Click the settings icon -> `All Settings` -> `Security & Privacy`.
    c. Under `Cross-signing`, click `Set up Secure Backup` and `Generate a Security key`
    d. Copy/Download your key and logout.
    e. Now you can login to the user account on Circles Android. When prompted with the `Recovery` dialog, enter your recovery key.
    f. You will then be prompted with configuring your workspace and will enter the app when completed.

## Notable differences between Circles playbook and upstream playbook
* Playbook supports 'pre-sever' setup commands to be ran before roles are executed. Can ignore as not needed for most deployments.
* Element fork (https://github.com/circles-project/element-web/tree/michael/element-swiclops): This is a customized version of Element that allows you to login to Circles/Matrix accounts configured using Swiclops authentication. This is currently used as a workaround for Android user registration for setting up the key backup.
* Circles Synapse fork (https://github.com/circles-project/synapse): Primarily contains minor changes and performance improvements to Synapse's presence system. Using upstream Synapse works fine, however Synapse version beyond `v1.105.1` has not been tested.
* Matrix media repo (https://github.com/circles-project/matrix-media-repo): Contains additional enhancements such as per-user storage quotas and S3 pre-signed url redirection. Using upstream media repo should work, however versions beyond `v1.3.6` have not been tested.
* Postgres S3 backup role (https://github.com/Michael-Hollister/postgres-backup-s3): Service that performs backups of database and uploads to S3. This role is not used in the example configuration since S3 is not configured.
* Swiclops (https://github.com/circles-project/swiclops): An alternative matrix authentication subsystem. Documentation / configuration options can be found at:
  * Repo readme: https://github.com/circles-project/swiclops
  * Documentation: https://github.com/circles-project/swiclops/tree/master/Docs
  * Ansible configuration options: https://github.com/circles-project/ansible-role-swiclops/blob/main/defaults/main.yml
