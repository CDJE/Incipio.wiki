* phpStorm for Symfony
* pre-commit hook
* article git, conventions, best practices, config - local ou global, alias
* bash autocomplete
* aliases
* symfony command autocomplete

# Git workflow

You do not have the rights to directly write on the project. Hence if you wish to push some code, the best thing to do is to **fork** the project. Once done, you will have a copy of the the repository [CDJE/Incipio](https://github.com/CDJE/Incipio) to your own namespace, with write access.

On your fork, you can develop and do changes as you wish. We recommend you to do your modifications in separate branches so that you can keep the original branches up to date with the original repository.

## Keep your fork up to date

`TODO`

## Submit your code

`TODO`

* Use Git from the VM

# Getting started

To ease the development process, we configured a Virtual Machine just for you. The only thing you have to do is to install the requirements and the deployment will be done with only one command. To achieve this result, we are using [Vagrant](http://docs.vagrantup.com/) and [Ansible](http://docs.ansible.com/).

## Install

* Install [Vagrant](http://docs.vagrantup.com/v2/installation/) and [Ansible](http://docs.ansible.com/intro_installation.html).
* Clone your fork and go inside the cloned repository
* Start the Vagrant VM: `vagrant up`

Done! Now you can access to the application and log on to the VM. The characteristics of the VM are detailed next.

## Usage

* HTTP access: `http://localhost:8080`
* SSH access: `vagrant ssh`
* MySQL server:
    * user : `root`
    * no password
    * for remote access: specify `127.0.0.1` as host (port `3306`) (requires MySQL client)
* redis access:
    * remote access allowed (requires redis client)
    * host: `127.0.0.1`
    * port: `6379`

If you wish to reload configuration: `vagrant provision`

If you need to execute a root command, you can either use `sudo` or login as root the root user with `su` (password:
`vagrant`).

If you wish to change the port used because they overlap with already used ports or whatever your reason is, check
the configuration in the `Vagrantfile`.

# Default configuration

The VM container is configured via Ansible:

* Latest version of [Jessie](https://www.debian.org/releases/jessie/index.en.html) (Debian 8)
* [Wget](http://www.gnu.org/software/wget/) & [cURL](http://curl.haxx.se/)
* [nginx](http://nginx.org/)
* [Git](http://git-scm.com/)

PHP Environment:
* [PHP5.6](http://php.net/)
* [PHP CLI](http://www.php-cli.com/)
* [PHP5 FPM](http://php-fpm.org/)
* [Pear](http://pear.php.net/)
* [Composer](https://getcomposer.org/)
* [Mcrypt](http://php.net/manual/fr/book.mcrypt.php)
* [Xdebug](http://xdebug.org/)
* [PsySH](http://psysh.org/)

Databases:
* [Redis](http://redis.io/)
* [MySQL](https://www.mysql.fr/)

Git:
* Aliases
* Default push method set to `current`
* Global gitignore preconfigured to ignore `linux`, `intelliJ`, `NetBeans` and `Eclipse` files
* For more: `git config --global --list`

Shell aliases: run `alias` to see the available aliases.