# nas-fast-pull

Fast `rclone`-based file pulls from a Synology NAS over Tailscale, tuned for
high-latency long-distance links (e.g. pulling from a home NAS in one country
while abroad). Includes a playbook an AI agent (like Claude Code) can read and
run for you.

> **Before using:** replace every `<PLACEHOLDER>` below with your own values.
> Keep your real values in a **private, local copy** — don't commit them.

---

## The idea

Over a long-distance link, latency (~200ms+) is unavoidable and a single-stream
copy (`scp`, SMB/Finder drag) can't fill the pipe. Splitting one file into many
parallel streams lets you actually reach your upload ceiling. That's the whole trick.

**Your hard ceiling is the NAS side's *upload* speed** — no tool beats it.
Measure it on the NAS's network with `networkQuality -v` (macOS) and read
"Uplink capacity".

---

## Setup (one time)

Install rclone on the **machine you pull to** (not the NAS):

```
brew install rclone          # macOS
# or: curl https://rclone.org/install.sh | sudo bash   # Linux
```

Create two remotes — one for the local LAN, one for remote access via Tailscale:

```
rclone config create nas    sftp host <NAS_LAN_IP>        user <USER> port 22
rclone config create nas-ts sftp host <NAS_TAILSCALE_IP>  user <USER> port 22
```

Set the password (zsh syntax; use bash syntax if on bash):

```
rclone config update nas    pass "$(read -rs '?NAS password: ' p; echo $p)"
rclone config update nas-ts pass "$(read -rs '?NAS password: ' p; echo $p)"
```

Test:

```
rclone lsd nas:
```

---

## Pulling a file

**Single large file:**

```
rclone copy "nas:<SHARE>/<PATH>/<FILE>" ~/Downloads \
  --multi-thread-streams 8 --multi-thread-cutoff 20M --ignore-checksum -P
```

**Many small files (a folder):**

```
rclone copy "nas:<SHARE>/<PATH>/<FOLDER>" ~/Downloads/dest \
  --transfers 16 --multi-thread-streams 4 --multi-thread-cutoff 20M --ignore-checksum -P
```

- On the home LAN → use remote `nas`.
- Remotely over Tailscale → use remote `nas-ts`.
- `-P` shows live speed. A Synology mount path like `/Volumes/<SHARE>/a/b.zip`
  maps to `nas:<SHARE>/a/b.zip` (drop the `/Volumes/` prefix).

---

## Notes / gotchas

- **`--ignore-checksum` is intentional.** Some Synology setups make rclone's
  post-transfer `md5sum` fail with a false "corrupted on transfer" error even on
  good files. The flag silences it; SFTP/TCP still protect integrity.
- **The "No host key validation" notice is harmless.** To silence it, set
  `known_hosts_file` or use `--sftp-pin-host-key`.
- **Don't bother with BBR / cipher tuning / WebDAV tricks** unless your NAS CPU is
  genuinely the bottleneck (rare — most NAS crypto outruns home upload speeds).
  Parallel streams are what matter.

---

## Troubleshooting slow remote pulls

If a pull over Tailscale feels slower than your known upload ceiling, check the
connection type **first**:

```
tailscale ping <NAS_TAILSCALE_NAME>
```

- **"direct ..."** → you're at full speed. Nothing to fix.
- **"via DERP / relay ..."** → traffic is detouring through a relay server. Get a
  direct connection by enabling **IPv6 end-to-end** on the NAS
  (DSM → Control Panel → Network → interface → enable IPv6), which lets Tailscale
  hold a direct IPv6 link. Doable remotely via the DSM web UI.

---

## Using with an AI agent

Drop this file in a folder, start your agent there, and say:

> "read README.md, then download `<FILE>`"

It has the path-conversion rule, the LAN-vs-remote switch, the relay check, and
the tuning facts, so it can build and run the right command without re-diagnosing.

---

## License

MIT (or your choice).
