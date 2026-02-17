# Monica CRM Ansible Role

[![Galaxy](https://img.shields.io/badge/galaxy-kevit.monica-blue.svg?style=flat)](https://galaxy.ansible.com/kevit/monica)
[![Build Status](https://travis-ci.org/kevit/ansible-role-monica.svg?branch=master)](https://travis-ci.org/kevit/ansible-role-monica)

This Ansible role installs and configures Monica CRM (Personal Relationship Manager) on Debian-based (Ubuntu/Debian) and RedHat-based (CentOS/RHEL/Rocky) systems. It sets up Nginx as the web server, PHP-FPM for processing, clones the Monica repository, installs Composer dependencies, configures .env, sets up cron for scheduler, and applies necessary permissions. The role does not install the database (MySQL/MariaDB) — it must be set up externally and credentials provided via variables.

Supports modern PHP versions (8.2 for Debian, 8.1 for RedHat) as required by Monica v4+.

## Requirements

- Ansible >= 2.9
- Supported OS:
  - Debian 9-12 (Stretch to Bookworm)
  - Ubuntu 18.04-22.04
  - EL (CentOS/RHEL/Rocky) 7-8
- Pre-installed external MySQL/MariaDB database (role configures connection but doesn't install DB)
- Git and internet access for cloning Monica repo and Composer
- For RedHat: EPEL and Remi repositories will be installed automatically
- For testing: Molecule with Docker driver

## Role Variables

| Name                        | Default Value          | Description                                      |
|-----------------------------|------------------------|--------------------------------------------------|
| `monica_install_dir`        | `/srv/monicahq`        | Installation directory for Monica source          |
| `monica_web_server`         | `nginx`                | Web server (fixed to nginx)                      |
| `monica_php_version_debian` | `8.2`                  | PHP version for Debian (via sury repo)           |
| `monica_php_version_redhat` | `8.1`                  | PHP version for RedHat (via remi repo)           |
| `monica_php_service_debian` | `php{{ monica_php_version_debian }}-fpm` | PHP-FPM service name for Debian                  |
| `monica_php_service_redhat` | `php-fpm`              | PHP-FPM service name for RedHat                  |
| `monica_web_user_debian`    | `www-data`             | Web user for Debian                              |
| `monica_web_group_debian`   | `www-data`             | Web group for Debian                             |
| `monica_web_user_redhat`    | `nginx`                | Web user for RedHat                              |
| `monica_web_group_redhat`   | `nginx`                | Web group for RedHat                             |
| `monica_db_type`            | `mysql`                | Database type (mysql or pgsql)                   |
| `monica_db_host`            | `127.0.0.1`            | Database host                                    |
| `monica_db_port`            | `3306`                 | Database port                                    |
| `monica_db_name`            | `monica`               | Database name                                    |
| `monica_db_user`            | `monica`               | Database user                                    |
| `monica_db_password`        | (empty)                | Database password (required, set in playbook)    |
| `monica_app_key`            | `some-random-key`      | Laravel app key (auto-generated if empty)        |
| `monica_server_name`        | `localhost`            | Nginx server_name                                |
| `monica_max_upload_size`    | `20M`                  | Nginx client_max_body_size for uploads           |
| `monica_base_packages_debian` | List (git, etc.)     | Base packages for Debian (customizable)          |
| `monica_php_packages_debian`  | List (php8.2-*)      | PHP packages for Debian                          |
| `monica_base_packages_redhat` | List (git, etc.)     | Base packages for RedHat                         |
| `monica_php_packages_redhat`  | List (php-*)         | PHP packages for RedHat                          |

For full list, see `defaults/main.yml`. Override in your playbook as needed.

## Dependencies

- [geerlingguy.composer](https://galaxy.ansible.com/geerlingguy/composer) — for installing Composer and dependencies.

Install via `ansible-galaxy install geerlingguy.composer`.

## Example Playbook

```yaml
- hosts: monica_servers
  become: true
  vars:
    monica_db_password: "your_secure_password"
    monica_server_name: "crm.example.com"
    monica_app_key: "base64:your_app_key_here"
  roles:
    - kevit.monica  # Or your forked role name
```

Run with `ansible-playbook -i inventory playbook.yml`.

## Testing

This role uses Molecule for testing on multiple distros (Debian 11, Rocky 8). To test:

1. Install Molecule: `pip install molecule[docker] ansible-lint`
2. Run `molecule test`

Tests include convergence, idempotency, verifies (services running, directories exist, smoke test web access).

## License

Apache 2.0
