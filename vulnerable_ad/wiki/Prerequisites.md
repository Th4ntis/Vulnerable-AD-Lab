# Prerequisites

Everything you need in place before [[Installing the Role]] and [[Deploying on Ludus]].

## 1. A working Ludus install

You need a **Ludus server** running on Proxmox and the **`ludus` CLI client** configured to talk to it. If you do not have Ludus yet, follow the official install guide: <https://docs.ludus.cloud/docs/intro>.

Confirm your client is connected and authenticated:

```bash
ludus version          # client + server version
ludus user whoami      # confirms your API key is set and who you are
```

If `ludus` is not authenticated, set your API key (an admin issues it, or you create one for yourself):

```bash
export LUDUS_API_KEY="<your-api-key>"     # or run: ludus apikey
```

> Each Ludus user owns exactly **one range**, identified by a range number. You do not "create" a range as a separate object — it exists for your user, and you shape it by setting a config and deploying. See [[Deploying on Ludus]].

## 2. Base VM templates built

The range config references these base templates:

| Template | Used by |
|---|---|
| `win2022-server-x64-template` | DC01, SRV02 |
| `kali-x64-desktop-template` | kali (attacker) |

Templates must be **built once** on the Ludus server before any VM can use them. List what you have, and build what is missing:

```bash
ludus templates list                 # see which templates exist / are built
ludus templates build                # build all not-yet-built templates
ludus templates status               # watch build progress
```

If your template names differ from the table above, either build the expected ones or edit the `template:` fields in `ad-ludus/range-config.yml` to match `ludus templates list`. See [[Range Configuration]].

## 3. Internet during the first deploy

Some AD CS steps install PowerShell modules from the PSGallery on the CA host (`ADCSTemplate` for ESC1–ESC4, `PSPKI` for ESC7). The VMs reach the internet through the Ludus router by default, so this normally just works — **but do not enter `ludus testing` mode before the first deploy**, because testing mode cuts internet and snapshots the VMs. Details and the fallback behaviour are on [[Toggling ADCS ESC Paths]] and [[Troubleshooting]].

## 4. Attacker tooling (optional)

The `kali` VM is your attack box. The shipped config deploys it as a plain Kali box
with no tooling role. To get the offensive tooling, you can:

- use the separate `Kali-Lab/` project to install it automatically, or
- `pipx install` the tools yourself on the box: `netexec` (nxc), `certipy-ad`, `impacket`, `bloodhound-python`.

## Checklist

- [ ] `ludus version` and `ludus user whoami` succeed
- [ ] `ludus templates list` shows the Windows + Kali templates as **built**
- [ ] You have the role files (`ludus_vulnerable_ad`) on or reachable from the Ludus host
- [ ] You are **not** in `ludus testing` mode yet
- [ ] You have authorization to run an intentionally vulnerable lab on this infrastructure

Next: [[Installing the Role]].
