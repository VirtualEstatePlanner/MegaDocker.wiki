# Documentation

## Scope of documentation

We're only concerned with documenting a few things:

1. Using the MEGADocker Application itself with the standard configuration/options
2. Configuring **Manikins** for common (but non-standard) use cases
3. Compiling a single source of documentation for the individual applications created by **Manikins**

[](#table-of-contents)
## Table of Contents

1. [Configuring MEGADocker](#configuring-megadocker)
2. [Using MEGADocker](#using-megadocker)
3. [Alternative Manikin Configuration](#alternative-manikin-configuration 'Jump to Alternative Manikin Configuration')
   1. [Core Manikins Alternative Configuration](#core-manikins-alternative-configuration 'Jump to Core  Alternative Manikin Configuration')
   2. [Optional Manikins Alternative Configuration](#optional-manikins-alternative-configuration 'Jump to Optional  Alternative Manikin Configuration')
4. [External Documentation](#external-documentation)
   1. [Core Manikins Documentation](#core-manikins-documentation 'Jump to this anchor')
   2. [Optional Manikins Documentation](#optional-manikins-documentation 'Jump to this anchor')

[](#configuring-megadocker)
## Configuring MEGADocker

[MEGADocker Application](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation)
[Requirements](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Requirements)
1. Install Docker on all of your hosts
   1. [Docker Desktop (macOS)](https://download.docker.com/mac/stable/Docker.dmg)
   2. [Docker Desktop (Windows)](https://download.docker.com/win/stable/Docker%20Desktop%20Installer.exe)
   3. [Docker Engine (linux)]()
      1. [AWS](https://console.aws.amazon.com/cloudformation/home#/stacks/new?stackName=Docker&templateURL=https://editions-us-east-1.s3.amazonaws.com/aws/stable/Docker.tmpl)
      2. [Azure](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fdownload.docker.com%2Fazure%2Fstable%2FDocker.tmpl)
      3. [CentOS](https://docs.docker.com/engine/install/centos/#installation-methods)
      4. [Debian](https://docs.docker.com/engine/install/debian/#installation-methods)
      5. [Fedora](https://docs.docker.com/engine/install/fedora/#installation-methods)
      6. [Ubuntu](https://docs.docker.com/engine/install/ubuntu/#installation-methods)
      7. [Raspbian](https://phoenixnap.com/kb/docker-on-raspberry-pi)
2. [Configure Docker Swarm](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Configure-Docker-Swarm)
   1. Initialize your swarm by running `docker swarm init` on any node.  It is now the manager in a 1-node swarm.  It will give you additional information about joining other nodes to your swarm.
   2. Join additional manager nodes with `docker swarm join --manager`
   3. Join additional worker nodes with `docker swarm join --worker`
3. [Cloudflare Setup](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Cloudflare)
   1. [Create an account](https://dash.cloudflare.com/sign-up)
   2. [Use Cloudflare For DNS](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Use-Cloudflare-For-DNS)
   3. [Create Subdomains](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Subdomains)
   4. [Generate an API Token](https://dash.cloudflare.com/profile/api-tokens) with `Zone.Zone Settings`, `Zone.Zone`, and `Zone.DNS` privileges
4. Forward Network Ports To Your Swarm - this is far beyond the scope of this (or any) document, but fundamentally you will want to have a DHCP reservation in your router (or static local IP address) for one of your manager nodes at each WAN IP address.  You must then forward TCP ports `80`, `443`, and `8080` to that host.  Check documentation for your router (or beg your network administrator) to find out more about your particular process.
   1. If you can't use `80`,`443`, or `8080` for some reason, you can change those ports in the `traefik` service of your **Mob's** `.yml` file.  Doing this will require you to explicitly declare the port of your service when you connect to it and is not recommended for many reasons.  You must update the following yml entries:
      1. `services > traefik > ports`
      2. `services > traefik > command > - '--entrypoints.plainhttp.address=:'`
      3. `services > traefik > command > - '--entrypoints.encryptedhttp.address=:'`
      4. `services > traefik > deploy > labels - 'traefik.http.services.traefik.loadbalancer.server.port='`

[TOC](#table-of-contents 'Jump back to the Table of Contents')

[](#using-megadocker)
## Using MEGADocker

### Launching MEGADocker
1. Launch application
   1. [MEGADocker.net](https://www.megadocker.net)
   2. [Download Desktop Application](https://github.com/VirtualEstatePlanner/MegaDocker/releases)
   3. [Compile It Yourself](https://github.com/VirtualEstatePlanner/MegaDocker/)

### Enabling Optional Services
2. Select your optional services from the list on the left.  Grayed-out services are mandatory (core services) for MEGADocker to run.

### Configuring Your Services
3. Fill in your settings in the list on the right.  When they are validated, the light at the right end of each row will turn green.  When all of your settings are validated, the green light at the top-right corner will turn green and the Download button at the bottom will activate.  Don't close this window unless you are certain your settings are correct.

### Downloading your Mob
4. Download your `.zip` file and unzip it in a location on a manager node where you want to store your data.

### Testing Your Mob
5. From the directory you unzipped, run `./launchstack.sh` to test your **Mob**.  If everything was configured correctly, your swarm will download the required docker images and create the services you chose.
6. You can use `docker service ls` to monitor the status of your **Mob**.  You will still be using a staging environment certificate from Let's Encrypt, so your services may require you to accept a certificate manually in your web browser. Once every service spins up correctly (and stays up), run `cat traefik/acme.json && ls -GRal traefik/ssl` to verify that you have successfully generated staging certificates and outputting them into discrete files.

### Creating Live Production SSL Certificates from Let's Encrypt
7. Once you have verified that your Let's Encrypt staging certificates are there, we can set Traefik to generate trusted production certificates.  Run `./stopstack.sh`, and then edit your `.yml` file's entry for `services > traefik > command > - '--certificatesresolvers.cloudflarecerts.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory'` to read as
   `- '--certificatesresolvers.cloudflarecerts.acme.caserver=https://acme-v02.api.letsencrypt.org/directory'`, then run `./launchstack.sh` to generate your trusted certificates.`

[TOC](#table-of-contents 'Jump back to the Table of Contents')

[](#alternative-manikin-configuration)
## Alternative Manikin Configuration

[](#core-manikins-alternative-configuration)
### Core Manikins Alternative Configuration

[](#optional-manikins-alternative-configuration)
### Optional Manikins Alternative Configuration

[TOC](#table-of-contents 'Jump back to the Table of Contents')

[](#external-documentation)
## External Documentation

[](#core-manikins-documentation)
### Core Manikins Documentation

1. [Duplicati Manikin (Backups)]()
2. Dynamic DNS
3. GitLab (not implemented yet)
4. [Swarmpit Manikin (Docker Swarm GUI)](https://github.com/swarmpit/swarmpit/blob/master/doc/configuration.md)
5.  LDAP Manikin (Authentication)
   1. [OpenLDAP](https://www.openldap.org/doc/)
   2. [Authelia]
   3. [phpMyLDAPAdmin]
6. Traefik Manikin (Reverse Proxy)
   1. [Traefik](https://docs.traefik.io/)
   2. [ldez/traefik-certs-dumper](https://github.com/ldez/traefik-certs-dumper/tree/master/docs)

[](#optional-manikins-documentation)
### Optional Manikins Documentation

1. Baby Buddy (not implemented yet)
2. Calibre (not implemented yet)
3. Drupal
4. ELK (not implemented yet)
5. E-mail
6. Ghost
7. Grocy
8. Heimdall
9. Kanboard
10. Ledger (not implemented yet)
11. MediaCenter (not implemented yet)
12. NextCloud (not implemented yet)
13. Nginx
14. Pihole
15. Portainer
16. PrivateBin (not implemented yet)
17. RocketChat
18. Visualizer
19. VSCode (not implemented yet)
20. WordPress

[TOC](#table-of-contents 'Jump back to the Table of Contents')
