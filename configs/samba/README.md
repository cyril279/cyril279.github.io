# Samba Quadlet (rootful)

### TLDR:
[/etc/containers/systemd/samba.container](./samba.container)

[/etc/samba-container/samba.env](./samba.env)

## Pre-req's
- users 'cyril' & 'containers' exist on the host
- groups 'media', 'family', and 'stewards' exist on the host
- cyril belongs to family, stewards and media
- containers belongs to media
- paths exist on the host:
  - /srv/media
  - /srv/commons
  - /srv/cabinet

## Deets
The access model is:

| Area | `cyril` | `dubfam` | Rootless media services |
|---|---:|---:|---:|
| Media | RW | RO | RW |
| Commons | RW | RW | none |
| Cabinet | RW | none | none |

Host groups:

```text
media      GID 2000
family     GID 2001
stewards   GID 2002
```

Container Samba users:

```text
cyril
    UID 1001
    groups: media, family, stewards

dubfam
    UID 3001
    groups: family
```

The important contract between the **host** and the rootful Samba container is the numeric GID:

```text
HOST                         SAMBA CONTAINER

media      2000     <---->   media      2000
family     2001     <---->   family     2001
stewards   2002     <---->   stewards   2002
```

---

## 2. Host filesystem

### Media

Keep `containers` as owner because the existing rootless applications write here:

```text
/srv/media
    containers:media
```

Typical permissions:

```text
directories: 2775
files:       0664
```

This is deliberate:

- `containers` gets RW through **ownership**, avoiding dependence on supplementary-group propagation for the existing rootless applications.
- `cyril` gets RW through group `media`.
- `dubfam` gets read/traverse through `other`, but not write.

Add the host users appropriately:

```bash
sudo usermod -aG media containers
sudo usermod -aG media cyril
```

Do **not** add `dubfam` to `media`.

### Commons

Target:

```text
cyril:family
directories: 2770
files:       0660
```

For example:

```bash
sudo chown cyril:family /srv/commons
sudo chmod 2770 /srv/commons
```

`cyril` and Samba's `dubfam` identity both have RW through the appropriate POSIX credentials.

### Cabinet

Target:

```text
cyril:stewards
directories: 2770
files:       0660
```

For example:

```bash
sudo chown cyril:stewards /srv/cabinet
sudo chmod 2770 /srv/cabinet
```

Only the steward identity should reach this tree.

---

## 3. Why directories are `27xx`

The leading `2` is the setgid bit. For example, `2770` appears approximately as:

```text
drwxrws---
```

On a directory, setgid causes newly-created children to inherit the parent directory's group. Thus something created beneath `/srv/commons`, owned by `cyril:family`, continues to use group `family` rather than unexpectedly getting the creator's primary group.

---
create [/etc/samba-container/samba.env](./samba.env)  
Then restrict it appropriately:

```bash
sudo chown root:root /etc/samba-container/samba.env
sudo chmod 0600 /etc/samba-container/samba.env
```

The passwords themselves should **not** be stored there.

---

## 6. Two Samba accounts means two Podman secrets

Previously there was one:

```ini
Secret=smb_pass,type=env,target=ACCOUNT_cyril
```

Create separate secrets:

```text
smb_pass_cyril
smb_pass_dubfam
```

Expose them as:

```ini
Secret=smb_pass_cyril,type=env,target=ACCOUNT_cyril
Secret=smb_pass_dubfam,type=env,target=ACCOUNT_dubfam
```

The names on the two sides have different purposes:

```text
Podman secret             Container environment

smb_pass_cyril      -->   ACCOUNT_cyril
smb_pass_dubfam     -->   ACCOUNT_dubfam
```

---

## 7. Re-create the secrets in rootful Podman

The existing secret belongs to the **rootless Podman context of `containers`**. The new system Quadlet uses **rootful Podman**.

Create the new secrets as root:

```bash
printf '%s' 'PASSWORD' | sudo podman secret create smb_pass_cyril -
printf '%s' 'PASSWORD' | sudo podman secret create smb_pass_dubfam -
```

Verify:

```bash
sudo podman secret ls
```

Do not be surprised if this shows a different collection:

```bash
sudo -u containers podman secret ls
```

Root and `containers` have separate Podman contexts.

---

Those are supplied by Podman secrets instead.

---

The guiding rule is:

> **POSIX group membership determines the maximum filesystem authority. Samba may further restrict it, but Samba does not manufacture additional POSIX privilege.**

---

## 10. Why `force directory mode = 2000` remains useful

```ini
directory mask = 0770
force directory mode = 2000
```

means new directories wind up with the setgid bit:

```text
0770
+
2000
----
2770
```

Therefore nested directories continue inheriting the correct POSIX group. It does **not** select which group a Samba client gets access to.

---

## 11. create [/etc/containers/systemd/samba.container]

---

## 12. Rootful systemd lifecycle

```bash
sudo systemctl daemon-reload
sudo systemctl start samba.service
sudo systemctl status samba.service
```

Logs and container state:

```bash
sudo journalctl -u samba.service
sudo podman ps
sudo podman logs samba
```

---

## 13. Verify identities inside Samba

```bash
sudo podman exec samba id cyril
sudo podman exec samba id dubfam
```

Expected conceptually:

```text
cyril:
  uid=1001
  groups include:
    2000 media
    2001 family
    2002 stewards
```

```text
dubfam:
  uid=3001
  groups include:
    2001 family

  NOT:
    2000 media
    2002 stewards
```

Check this **before debugging Samba itself**.

---

## 14. Verify numeric host ownership

Use numeric output so name resolution cannot conceal a mismatch:

```bash
ls -ldn /srv/media /srv/commons /srv/cabinet
```

The important GIDs should be:

```text
media       2000
commons     2001
cabinet     2002
```

Confirm the host group database:

```bash
getent group media
getent group family
getent group stewards
```

Expected:

```text
media     -> GID 2000
family    -> GID 2001
stewards  -> GID 2002
```

---

## 15. Test the Samba access matrix

| Test | Expected |
|---|---|
| `cyril` reads Media | Yes |
| `cyril` writes Media | Yes |
| `cyril` reads/writes Commons | Yes |
| `cyril` reads/writes Cabinet | Yes |
| `dubfam` reads Media | Yes |
| `dubfam` writes Media | **Denied** |
| `dubfam` reads/writes Commons | Yes |
| `dubfam` accesses Cabinet | **Denied** |

For each writable share, test:

1. Create a file.
2. Modify it.
3. Rename it.
4. Delete it.
5. Create a directory.
6. Create a file within that directory.

---

## 16. Inspect Samba-created files on the host

After creating representative files through both accounts:

```bash
ls -l /srv/commons
ls -l /srv/media
ls -l /srv/cabinet

ls -ln /srv/commons
ls -ln /srv/media
ls -ln /srv/cabinet
```

Inspect directories:

```bash
find /srv/commons -maxdepth 2 -type d -ls
find /srv/cabinet -maxdepth 2 -type d -ls
```

New directories should retain the intended group and setgid bit.

---

## 17. Verify existing rootless Media applications

Changing Media from:

```text
containers:users
```

to:

```text
containers:media
```

preserves the important property that `containers` remains the **owner**. Immich, Jellyfin, and Transmission therefore do not depend solely on the `media` supplementary group making it through their rootless namespaces.

Nevertheless, test each application after changing the filesystem group.

### Transmission

- Create or download a test item.
- Verify it can create directories.
- Verify it can create and rename files.

### Immich

- Upload a test asset.
- Verify processing succeeds.
- Verify resulting storage remains accessible.

### Jellyfin

- Verify playback and library scanning.
- If Jellyfin writes metadata into the media tree, test that functionality too.

Do this before recursively changing a large existing filesystem.

---

## 18. SELinux

The Quadlet uses:

```ini
Volume=/srv/media:/shares/media:z
Volume=/srv/commons:/shares/commons:z
Volume=/srv/cabinet:/shares/cabinet:z
```

The `:z` suffix asks Podman to apply an SELinux label appropriate for content shared with containers.

Treat SELinux denials separately from POSIX permission failures. Do not try to fix an SELinux denial by changing `0770` to `0777`; that does not address the policy failure.

---

## 19. Keep the old Samba setup temporarily

Stop the old rootless service rather than deleting it first. This retains a known configuration and rollback point while establishing:

```text
system Quadlet
    +
rootful Podman
    +
new secrets
    +
new GID mapping
    +
new filesystem groups
```

Only remove the old rootless Samba Quadlet after the replacement passes the full access matrix.

---

## 20. Pin the Samba image after validation

During initial setup:

```text
ghcr.io/servercontainers/samba:smbd-only-latest
```

is convenient.

Once everything works, replace `latest` with a version-specific tag of the form:

```text
smbd-only-a<Alpine version>-s<Samba version>
```

Because the Quadlet uses:

```ini
AutoUpdate=registry
```

pinning an explicit version line is especially important. It makes updates deliberate rather than allowing `latest` to redefine the production environment unexpectedly.

---

# Condensed migration checklist

## Host

- [ ] `media` group exists at GID 2000.
- [ ] `family` group exists at GID 2001.
- [ ] `stewards` group exists at GID 2002.
- [ ] `containers` belongs to `media`.
- [ ] `cyril` belongs to `media`, `family`, and `stewards`.

## Filesystem

- [ ] Media is `containers:media`.
- [ ] Commons is `cyril:family`.
- [ ] Cabinet is `cyril:stewards`.
- [ ] Directory setgid bits are established.

## Configuration

- [ ] `samba.env` moved to `/etc/samba-container/`.
- [ ] Cyril UID is 1001.
- [ ] `dubfam` UID is 3001.
- [ ] Container GIDs exactly match host GIDs.
- [ ] `GROUPS_cyril=stewards,family,media`.
- [ ] `GROUPS_dubfam=family`.
- [ ] No unnecessary `force group` directives.
- [ ] `force directory mode = 2000` is present.

## Secrets

- [ ] Rootful `smb_pass_cyril` created.
- [ ] Rootful `smb_pass_dubfam` created.
- [ ] `sudo podman secret ls` shows both.

## Quadlet

- [ ] Moved to `/etc/containers/systemd/samba.container`.
- [ ] `UserNS=keep-id` removed.
- [ ] Runs as a system service, not a `containers` user service.
- [ ] Three volumes mounted.
- [ ] Two `Secret=` directives configured.
- [ ] `EnvironmentFile` points to the new location.

## Verify container

- [ ] `id cyril` shows GIDs 2000, 2001, and 2002.
- [ ] `id dubfam` shows family GID 2001 only.
- [ ] All mounted paths are accessible as intended.

## Verify SMB

- [ ] Cyril: Media RW.
- [ ] Cyril: Commons RW.
- [ ] Cyril: Cabinet RW.
- [ ] `dubfam`: Media RO.
- [ ] `dubfam`: Commons RW.
- [ ] `dubfam`: Cabinet denied.

## Verify existing services

- [ ] Transmission works.
- [ ] Immich works.
- [ ] Jellyfin works.

## Finish

- [ ] Inspect resulting UID, GID, and modes on the host.
- [ ] Check SELinux if permission behavior is unexpected.
- [ ] Remove the obsolete rootless Samba service only after testing.
- [ ] Pin Samba to an explicit image version once stable.
