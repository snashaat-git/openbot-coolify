# openbot-coolify

Coolify deployment compose for the self-hosted OpenBot server
(`ghcr.io/openbot-hub/openbot:latest`, upstream https://github.com/openbot-hub/openbot).

- Publishes only the setup/sign-in page on loopback `127.0.0.1:3312` -> container `8080`;
  host nginx proxies `https://nod.snashaat.com` to it.
- Reuses the pre-existing Docker volume `openbot_openbot-data` (declared external) so
  OpenBot's agents, sessions, keyring and history are preserved.
- `security_opt: seccomp=/opt/openbot/seccomp.json` points at the host copy of
  `seccomp.json` in this repo (`/opt/openbot/seccomp.json` on the VPS). The Electron
  sandbox fails without this profile.
