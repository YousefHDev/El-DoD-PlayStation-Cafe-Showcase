# Deployment Overview

## Runtime

- **Host:** a Windows machine on the café LAN, running the Node.js application
  as an **NSSM-managed Windows service** so it starts on boot and restarts on
  failure without staff intervention.
- **Database:** MongoDB deployed as a **replica set** on the same host,
  providing redundancy for the venue's financial records.
- **Client delivery:** the PWA (static assets + service worker) is served by
  the same process, so there is a single thing to deploy and supervise.

## Network model

- **LAN-first:** reception desktops, station tablets, and staff phones connect
  over the local network. All core operations work with no internet.
- **Restricted remote access:** authorized remote access is provided through a
  controlled channel (e.g. a tailnet) and is **read-only** — remote viewers can
  see live state but cannot mutate venue data. This keeps the attack surface
  minimal while still letting the owner check the floor remotely.

## Operations

- **Health:** the runtime lease/heartbeat (see
  [reliability and recovery](reliability-and-recovery.md)) lets the supervisor
  detect an unhealthy process.
- **Backups:** MongoDB data is the venue's financial record; backup practice
  treats it as such.
- **Updates:** the app is updated by deploying a new build to the service host;
  the PWA's service worker rolls clients forward on next load.

## Why this shape

A café needs the system to be **boring**: always on, always reachable on the
LAN, and recoverable without an engineer on-site. A single supervised process
+ embedded static client + local MongoDB is the simplest topology that delivers
that.
