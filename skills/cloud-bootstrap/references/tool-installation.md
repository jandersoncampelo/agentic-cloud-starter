# Tool installation

Select the official instructions for the detected platform. Review installer contents and package provenance, prefer pinned versions and user-local installs; obtain approval for any global installation, privilege elevation or additional system changes. Do not pipe remote scripts directly into a shell. Do not change execution policies or disable certificate checks.

- Git/SSH: use trusted OS distribution packages if missing; Git is normally already present.
- Node/npm: consult https://nodejs.org/en/download and the Cloudflare CLI package's current engines constraints. Reuse compatible installations.
- OCI CLI: https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/cliinstall.htm and https://github.com/oracle/oci-cli. Choose the official platform-specific method; verify `oci --version`.
- Cloudflare CLI: https://github.com/cloudflare/cf documents `npm install -g cf`. Verify package identity and choose an approved version (`cf@<version>`); prefer a user-local prefix when supported. Verify `cf --help` and package version using package metadata. Do not confuse `cf` with cloudflared or Wrangler.
- Skills CLI: https://github.com/vercel-labs/skills. Verify npm package provenance and approved version before running `npx skills@<version> --help`; npx can install code even for help.

After each installation verify command availability in the current shell; if PATH or session refresh is required, report it. Never automatically upgrade existing packages. Record any unpinned installation and why. On failure inspect redacted diagnostics, do not retry blindly, and resume from observed state.
