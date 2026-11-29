# NEXUS — signed releases

Ready-to-run packages of the NEXUS panel (no source code). Every release is signed with the
NEXUS Ed25519 release key; the installer and the panel refuse anything not signed by it.

## Install on a new server (Debian / Ubuntu, amd64)

Point your domain's DNS A record at the server, then:

```bash
curl -fsSL https://github.com/Mohamad-AlSayed/nexus-releases/releases/latest/download/install.sh | sudo bash -s -- --domain panel.example.com
```

You choose the admin username and password during the install.

## Updates

The panel shows new releases by itself (Dashboard › Update). It verifies the signature, backs up,
updates and rolls back automatically if the new version does not start.

## Release signing key (Ed25519)

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAW9T1w+5BDH27IFSkpzqptoJTidAKsyYnNEAix4kas4Q=
-----END PUBLIC KEY-----
```
