# Install the IBSurgeon Encryption Plugin on Vanilla Firebird (AlmaLinux 9)

This guide shows how to install the IBSurgeon database encryption plugin
(`DbCrypt` + `KeyHolder`) on vanilla Firebird 3.0, 4.0 and 5.0 on AlmaLinux 9.

**Supported versions:** Firebird 3.0, 4.0, 5.0.
Firebird 2.5 is **not** supported. It has no encryption plugin API.

**Tested on:** 2026-11-19, AlmaLinux 9.9 (DigitalOcean droplets, `almalinux-9-x64`),
Firebird 3.0.14, 4.0.7 and 5.0.4 installed with the
[firebirdlinuxinstall](https://github.com/IBSurgeon/firebirdlinuxinstall) scripts,
plugin archives dated 2026-10-01. All commands below were run on these servers.

Run all commands as `root`.

---

## Summary of differences between versions

| Item | FB 3.0 | FB 4.0 | FB 5.0 |
|---|---|---|---|
| Plugin archive | `CryptPlugin-FB_30_LINUX_64bit.tar.xz` | `CryptPlugin-FB_40_LINUX_64bit.tar.xz` | `CryptPlugin-FB_50_LINUX_64bit.tar.xz` |
| Needs OpenSSL 1.1 (`compat-openssl11`) | **Yes** | **Yes** | No (uses system OpenSSL 3) |
| systemd service name | `firebird-superserver` | `firebird` | `firebird` |
| Encrypted backup with stock `gbak` | No (use `gbak` from the plugin archive) | Yes | Yes |
| `MON$DATABASE.MON$CRYPT_STATE` | No | Yes | Yes |

---

## Step 1. Install vanilla Firebird (skip if Firebird is already installed)

Use the IBSurgeon 1-step script. Example for Firebird 5.0 (use `30` or `40` for other versions):

```bash
cd /root
curl -LO https://raw.githubusercontent.com/IBSurgeon/firebirdlinuxinstall/refs/heads/main/fb_vanilla-50.sh
chmod +x fb_vanilla-50.sh
./fb_vanilla-50.sh
```

The script installs Firebird to `/opt/firebird`. SYSDBA password is `masterkey`.
Change this password on a production server.

## Step 2. Set the version variable

Set `V` to your Firebird version. All next steps use it.

```bash
V=50      # 30 = Firebird 3.0, 40 = Firebird 4.0, 50 = Firebird 5.0
FB=/opt/firebird
```

## Step 3. Download and unpack the plugin

```bash
cd /root
curl -LO https://cc.ib-aid.com/download/distr/crypt/CryptPlugin-FB_${V}_LINUX_64bit.tar.xz
mkdir -p /root/crypt
tar xJf CryptPlugin-FB_${V}_LINUX_64bit.tar.xz -C /root/crypt --strip-components=1
ls /root/crypt/Server/plugins
```

Expected files: `libDbCrypt.so`, `libKeyHolder.so`, `DbCrypt.conf`.

The archive has two folders:
- `Server/plugins` — files for the Firebird server.
- `Client` — client tools and libraries (needed only for encrypted backup on Firebird 3.0, see Step 10).

## Step 4. Install OpenSSL 1.1 (Firebird 3.0 and 4.0 only)

The plugins for Firebird 3.0 and 4.0 load `libcrypto.so.1.1`. AlmaLinux 9 has OpenSSL 3 by default.
Install the compatibility package from the AlmaLinux AppStream repository:

```bash
dnf install -y compat-openssl11
ls /usr/lib64/libcrypto.so.1.1
```

Skip this step for Firebird 5.0.

If you skip it on 3.0/4.0, `ALTER DATABASE ENCRYPT` fails with:
`Plugin DbCrypt: Library libcrypto.so.1.1 failed to load`.

## Step 5. Copy the plugin files

```bash
cp /root/crypt/Server/plugins/* $FB/plugins/
ls -l $FB/plugins | grep -iE 'crypt|key'
```

Other libraries are found automatically. On Firebird 4.0/5.0 the plugins need `libtomcrypt.so.1`;
it is already in `/opt/firebird/lib`, and the plugins find it through their RPATH (`$ORIGIN/../lib`).

## Step 6. Create the key file `KeyHolder.conf`

The archive does **not** contain a key file, and the plugin has no built-in keys.
You must create `$FB/plugins/KeyHolder.conf`.

Format: one key per line, name and 32 bytes (AES-256) in `0x..,` notation, with a comma at the end:

```
Key=Red 0x5a,0xa8,0xa2,...,0x7b,
```

Generate a random key named `Red`:

```bash
KEY=$(openssl rand -hex 32 | sed 's/../0x&,/g')
echo "Key=Red $KEY" > $FB/plugins/KeyHolder.conf
chown root:firebird $FB/plugins/KeyHolder.conf
chmod 640 $FB/plugins/KeyHolder.conf
cat $FB/plugins/KeyHolder.conf
```

**Important:**
- Save a copy of the key in a safe place **outside** this server. If you lose the key,
  you cannot open the encrypted database. Nobody can recover it.
- Key names are case-insensitive in SQL (`Red` is stored as `RED`).
- A key file on the same disk as the database is good for test and development.
  For production, ask IBSurgeon about other ways to give the key to the server.

## Step 7. Enable the key holder plugin

Choose one option.

**Option A — for one database** (`databases.conf`). Example for the `employee` sample database:

```bash
cat >> $FB/databases.conf <<'EOF'

employee = /opt/firebird/examples/empbuild/employee.fdb
{
    KeyHolderPlugin = KeyHolder
}
EOF
```

With option A, connect to the database by its alias (`localhost:employee`). This guide tested only alias connections.

**Option B — for all databases** (`firebird.conf`):

```bash
echo "KeyHolderPlugin = KeyHolder" >> $FB/firebird.conf
```

Option B is necessary if you restore an encrypted backup to a new file (Step 10).

## Step 8. Restart Firebird

```bash
# Firebird 3.0:
systemctl restart firebird-superserver
# Firebird 4.0 and 5.0:
systemctl restart firebird

systemctl list-units --type=service | grep -i firebird
```

## Step 9. Encrypt the database

Connect over TCP (`localhost:`), not by a local path without a host.

```bash
$FB/bin/isql localhost:employee -user SYSDBA -password masterkey <<'EOF'
alter database encrypt with "DbCrypt" key Red;
commit;
show database;
EOF
```

The plugin name `"DbCrypt"` is case-sensitive on Linux. Keep the double quotes.

Encryption runs in a background thread. It continues only while the database has a connection.
For a large database, keep a connection open until encryption is complete.

### Check the status

```bash
# Header: attributes and key name
$FB/bin/gstat -h /opt/firebird/examples/empbuild/employee.fdb | grep -iE 'attrib|key name'
#   Attributes      force write, encrypted, plugin DbCrypt
#   Encryption key name:    RED

# Page count (reads all pages — slow on a large database)
$FB/bin/gstat -e /opt/firebird/examples/empbuild/employee.fdb | grep -i pages
#   Data pages: total 115, encrypted 115, non-crypted 0
```

In `isql`, `show database;` prints `Database encrypted` (or `crypt thread not complete` while it runs).

Progress from SQL:

```sql
-- Firebird 3.0, 4.0, 5.0
select mon$crypt_page * 100.0 / mon$pages as percent_done from mon$database;
-- Firebird 4.0 and 5.0 only (0 = not encrypted, 1 = encrypted, 2/3 = in progress)
select mon$crypt_state from mon$database;
```

### Check that the key is necessary

```bash
mv $FB/plugins/KeyHolder.conf $FB/plugins/KeyHolder.conf.off
systemctl restart firebird            # firebird-superserver on 3.0
echo "select count(*) from employee;" | $FB/bin/isql localhost:employee -user SYSDBA -password masterkey
#   Statement failed, SQLSTATE = 08006
#   Invalid crypt key RED
#   -Key not set
mv $FB/plugins/KeyHolder.conf.off $FB/plugins/KeyHolder.conf
systemctl restart firebird            # firebird-superserver on 3.0
```

## Step 10. Backup and restore

**Warning:** a normal `gbak -b` of an encrypted database makes an **unencrypted** `.fbk` file.
The data in it is plain text. A normal restore makes an unencrypted database.
Use the commands below to keep the backup encrypted.

### Firebird 4.0 and 5.0 — stock `gbak`

```bash
# Encrypted backup
$FB/bin/gbak -b -user SYSDBA -password masterkey \
  -keyholder KeyHolder -keyname Red -crypt DbCrypt \
  localhost:employee /backup/employee.fbk

# Restore to an encrypted database (needs KeyHolderPlugin in firebird.conf, Step 7 option B)
$FB/bin/gbak -c -user SYSDBA -password masterkey \
  -keyholder KeyHolder -keyname Red -crypt DbCrypt \
  /backup/employee.fbk localhost:/data/employee_restored.fdb
```

The same options work through the Services Manager (`-se localhost:service_mgr`).

### Firebird 3.0 — `gbak` from the plugin archive

Stock `gbak` 3.0 has no crypt options. Use the `gbak` from the `Client` folder of the archive.
It needs a link `libcrypto.so` to OpenSSL 1.1 in its `lib` folder:

```bash
cp -r /root/crypt/Client /opt/fbcrypt-client
ln -sf /usr/lib64/libcrypto.so.1.1 /opt/fbcrypt-client/lib/libcrypto.so

# Encrypted backup
/opt/fbcrypt-client/bin/gbak -b -user SYSDBA -password masterkey \
  -keyfile $FB/plugins/KeyHolder.conf -keyname Red \
  localhost:employee /backup/employee.fbk

# Restore to an encrypted database (needs KeyHolderPlugin in firebird.conf, Step 7 option B)
/opt/fbcrypt-client/bin/gbak -c -user SYSDBA -password masterkey \
  -keyfile $FB/plugins/KeyHolder.conf -keyname Red \
  /backup/employee.fbk localhost:/data/employee_restored.fdb
```

## Step 11. Decrypt the database (if necessary)

```bash
$FB/bin/isql localhost:employee -user SYSDBA -password masterkey <<'EOF'
alter database decrypt;
commit;
show database;
EOF
```

Keep the key and the `KeyHolderPlugin` setting until `gstat -h` no longer shows `encrypted`.

---

## License file `DbCrypt.conf`

The archive contains a **trial** license `DbCrypt.conf` (copied to `$FB/plugins` in Step 5).
The trial in the 2026-10-01 archives has `ExpireDate=1796079600` = **1 December 2026**.
For production, replace `$FB/plugins/DbCrypt.conf` with your license file from IBSurgeon
and restart Firebird.

## Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `Library libcrypto.so.1.1 failed to load` | FB 3.0/4.0 without OpenSSL 1.1 | `dnf install -y compat-openssl11` (Step 4) |
| `Invalid crypt key RED` / `-Key not set` | No `KeyHolder.conf`, key name not in it, or `KeyHolderPlugin` not set for this database | Steps 6 and 7. With option A, connect by the alias |
| `Key not set (missing KeyHolder plugin in firebird.conf / databases.conf)` on `gbak -c` | Restore target has no `KeyHolderPlugin` | Set it in `firebird.conf` (Step 7 option B) |
| `Error loading OpenSSL dynamic library libcrypto.so` (FB 3.0 `gbak` from archive) | No `libcrypto.so` link | `ln -sf /usr/lib64/libcrypto.so.1.1 /opt/fbcrypt-client/lib/libcrypto.so` |

## Note about the `--crypt` option of the firebirdlinuxinstall scripts

The scripts `fb_vanilla-30/40/50.sh` have `--crypt` and `--crypt-only` options.
On AlmaLinux 9 they are **not enough**. As of 2026-11-19 they:
- do not install `compat-openssl11` (necessary for Firebird 3.0 and 4.0);
- do not create `KeyHolder.conf`, so `alter database encrypt ... key red` fails with `Key not set`;
- copy `Server/bin`, which is not in the current archives (`cp` prints an error).

Use the manual steps in this guide.
