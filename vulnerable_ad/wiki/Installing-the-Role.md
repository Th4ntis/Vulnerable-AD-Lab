# Installing the Role

Ludus runs Ansible roles from a store on the Ludus **server**. Before a range can apply `vulnerable_ad`, the role has to be added to that store.

## Option A — add from a local copy (simplest)

Copy the role directory (`AD-Lab/vulnerable_ad`) onto the Ludus host (or clone it there), then:

```bash
ludus ansible roles add -d /path/to/AD-Lab/vulnerable_ad
```

The `-d` flag installs a role from a **directory**.

## Option B — add from Git or Galaxy

Add a line to a `requirements.yml` and install from it:

```yaml
# requirements.yml
roles:
  - src: https://github.com/th4ntis/ludus_vulnerable_ad.git
    scm: git
    name: vulnerable_ad
```

```bash
ludus ansible roles add -r requirements.yml
```

## Verify the install — and note the registered name

```bash
ludus ansible roles list
```

Look at the name Ludus registered the role under. This role's `meta/main.yml` sets `role_name: vulnerable_ad` (namespace `th4ntis`), so it should appear as **`vulnerable_ad`** — which matches the `roles:` entry in `ad-ludus/range-config.yml`:

```yaml
roles:
  - vulnerable_ad
```

> If `ludus ansible roles list` shows it under a different name (for example `th4ntis.vulnerable_ad` or `ludus_vulnerable_ad`), change the `roles:` entries in `ad-ludus/range-config.yml` to match exactly, or the deploy will fail with "role not found." See [[Range Configuration]].

## Updating the role later

Re-running `ludus ansible roles add` overwrites the installed copy with your newer version. After updating, re-apply it to running VMs **without rebuilding them**:

```bash
ludus ansible roles add -d /path/to/AD-Lab/vulnerable_ad   # install new version
ludus range deploy -t user-defined-roles                  # re-run roles only
```

This is also the fast path after changing any toggle — see [[Toggling Vulnerabilities]].

Next: [[Deploying on Ludus]].
