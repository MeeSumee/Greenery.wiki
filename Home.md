# Introduction

Greenery is an opinionated NixOS repository owned by MeeSumee and licensed under the MIT License. Greenery serves its functionality for several devices distinctively classed either as Server or Client. A Server operating with the Greenery flake is headless, automated, and serves a purpose, whether its service hosting or internet forwarding/DNS proxy. A Client operating with the Greenery flake is either headless based on WSL or a feature-rich GUI experience with programs tailored for my day-to-day activities. Clients operate with minimal locally stored files and rely on servers for their activities. Due to my repository changing frequently based on device structure as well as hardware upgrades, devices and its purpose are not mentioned in the Wiki. Rather, it is referenced in the README of the repository.

## Zero trust policy

Greenery operates under a zero-trust policy via Tailscale. Tailscale is currently implemented due to the internet being operated under a CG-NAT.

All Services defined by MeeSumee consist of a username and a password and is defined as an age encrypted secret. In addition, firewall rules restrict access to only the Tailscale interface and the final barrier being the Tailscale grants policy which is currently private.

## "Chromebook"-like Clients

Greenery operates with clients without permanent locally-stored files. These files must be cloned to the server and consist of routine backups. With the means of a fully-declarative system, the client requires minimal setup with a nixos-rebuild based on the Greenery repository.

## Trusted Server

Greenery assumes one device is trusted and it MUST be a server. The server assumes the name of "greenery" and must withstand several security protocols, preventing remote data breaches as well as physical tampering. This however, trades enhanced security with convenience. This decision was made by MeeSumee at the making of this repository and may be subject to change.

Due to the server being trusted, backups are essential and follows a 3-2-1 policy of three copies stored on two different media, with one copy stored offsite. Currently the offsite backup is counter-intuitive and manual, requiring MeeSumee to connect a USB HDD to the server, manually backing up, and bringing it over to work

# Disaster Scenario

MeeSumee assumes in any day, a disaster is imminent, with the worst-case scenario being a fire destroying every machine he owns. Despite using a VPS for geolocation, it does not constitute as a trusted device, meaning an offsite backup must be utilized to restore any personal files. The benefit of nixos is the ability to git clone the Greenery repository in order to mostly restore a system, with the only modification being ```hardware-configuration.nix```.

In the worst-case scenario, a new trusted device must be selected to restore the pre-existing ssh key. This allows the reuse of pre-existing secrets. However, a new ssh key can be generated and secrets can be recreated individually, which is more optimal in a security standpoint.

# Flaws

Despite the disaster recovery plans as well as zero trust policy. There are numerous flaws that MeeSumee is yet to solve.
- The dependency of Tailscale as a platform for zero-trust. In the event of Tailscale disappearing, the network model must be redefined. 
- The assumption that GitHub remains the repository of choice which is a question Microslop will answer soon...
- The existence of a trusted device that can be exploited by a knowledgeable user.