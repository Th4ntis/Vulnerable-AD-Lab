# Deploying on Ludus

Ludus provisions the VMs, builds the domain, and runs the role for you. Assumes you
have finished [[Prerequisites]] and [[Installing the Role]].

In Ludus, your user already owns one **range**. Deploying means three things: give it a
**config** (which VMs to build, from `ad-ludus/range-config.yml`), **deploy** it (Ludus
creates the VMs, joins the domain, and runs the roles), then **connect** over the VPN.

## Full step-by-step

The complete end-to-end walkthrough - install the role, load the config, deploy,
connect over WireGuard, plus the lifecycle commands (re-deploy, `ludus testing`
snapshots, teardown) - lives in the deploy guide:

➡️ **[deploy-guides/Deploy-on-Ludus.md](../../deploy-guides/Deploy-on-Ludus.md)**

## Related

- Customize the VMs and vulns in the config: [[Range Configuration]]
- Turn vulnerabilities on/off: [[Toggling Vulnerabilities]] · [[Toggling ADCS ESC Paths]]
- Confirm the vulns landed: [[Verifying the Lab]]
- Attack the lab: [[Attack Paths]]
- Not using Ludus? [[Deploying without Ludus]]
- Something broke: [[Troubleshooting]]
