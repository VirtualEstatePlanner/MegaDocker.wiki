# Documentation

## Scope of documentation

We're only concerned with documenting a few things:

1. Using the MEGADocker Application itself with the standard configuration/options
2. Configuring **Manikins** for common (but non-standard) use cases
3. Compiling a single source of documentation for the individual applications created by **Manikins**

[](#table-of-contents)

## Table of Contents

1. [MEGADocker Application](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation)
   1. [Requirements](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Requirements)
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

2. [Alternative Manikin Configuration](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Alternative-Manikin-Configuration)
3. [Manikin Documentation](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Manikin-Documentation)
   1. [Core Manikin Documentation](https://github.com/VirtualEstatePlanner/MegaDocker/wiki/Documentation/Manikin-Documentation/Core-Manikin-Documentation)
      1. [OpenLDAP](https://www.openldap.org/doc/)
      2. [Traefik](https://docs.traefik.io/)

[TOC](#table-of-contents 'Jump back to the Table of Contents')
