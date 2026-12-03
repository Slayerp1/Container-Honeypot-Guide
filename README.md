# Container Honeypot Guide

A beginner-friendly guide to honeypots: what they are, the different types, how to isolate them safely with containers, how to log what attackers do, and what the risks are.

> Only run honeypots on infrastructure you own or are authorised to use, and check your hosting provider's terms of service.

---

## Table of Contents
1. [What is a honeypot](#what-is-a-honeypot)
2. [Types of honeypots](#types-of-honeypots)
3. [Common decoy services](#common-decoy-services)
4. [Isolation with containers](#isolation-with-containers)
5. [Redirecting traffic to decoys](#redirecting-traffic-to-decoys)
6. [Logging safely](#logging-safely)
7. [Banning scanners](#banning-scanners)
8. [Canary tokens](#canary-tokens)
9. [Risks and trade-offs](#risks-and-trade-offs)
10. [What you will see](#what-you-will-see)
11. [Popular open-source honeypots](#popular-open-source-honeypots)

---

## What is a honeypot

A honeypot is a system that **looks** like a real service but exists only to be attacked. Any interaction with it is suspicious by definition, so it produces high-signal data with almost no false positives.

Uses:
- Learn which attacks hit the internet right now
- Collect attacker IPs, credentials tried, payloads and tools
- Feed blocklists and detection rules
- Early warning inside a network (an internal honeypot touched = someone is moving laterally)

## Types of honeypots

| Type | Interaction | Risk | Data |
|---|---|---|---|
| Low-interaction | Fake banner, records the first bytes | Very low | Who, when, what port, first payload |
| Medium-interaction | Emulated shell/protocol (e.g. Cowrie) | Low–medium | Commands, credentials, downloads |
| High-interaction | Real OS and services | High | Full attacker behaviour |

Start with **low-interaction**: it never executes anything the attacker sends.

## Common decoy services

| Port | Service | What attackers try |
|---|---|---|
| 21 | FTP | Anonymous login, credential stuffing |
| 22 | SSH | Brute force, botnet droppers |
| 23 | Telnet | IoT botnets (Mirai variants) |
| 80 / 443 | HTTP(S) | Web shells, CMS exploits, `.env` / `.git` file grabs |
| 3306 | MySQL | Default credentials, ransom notes |
| 3389 | RDP | Brute force, BlueKeep-style probes |

## Isolation with containers

The honeypot must never become a stepping stone. Run each decoy in a locked-down container:

```bash
docker network create --internal decoy-net    # --internal = no route to the internet

docker run -d --name decoy1 \
  --network decoy-net \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --memory 64m --cpus 0.25 --pids-limit 64 \
  --tmpfs /logs:size=16m \
  --user 1000:1000 \
  my-decoy-image
```

| Option | Why |
|---|---|
| `--internal` network | Container cannot reach the internet (no outbound attacks, no malware downloads) |
| `--read-only` | Attacker cannot modify the container filesystem |
| `--cap-drop ALL` | No Linux capabilities (no raw sockets, no mounting, etc.) |
| `no-new-privileges` | setuid binaries cannot escalate |
| memory / cpu / pids limits | One decoy cannot exhaust the host |
| non-root user | Less damage from a container escape |

Additionally block, in the host firewall (`DOCKER-USER` chain):
- decoy → host
- decoy → other decoys
- decoy → internet

**Important:** containers share the host kernel. A kernel vulnerability can allow escape. For stronger isolation use a separate VM or a separate, disposable server.

Recycle containers regularly (destroy and recreate) so anything left behind disappears.

## Redirecting traffic to decoys

Instead of publishing ports with Docker, you can DNAT incoming connections to decoy containers with iptables, and spread them across several decoys at random:

```bash
iptables -t nat -N DECOY
iptables -t nat -A PREROUTING -i eth0 -p tcp -j DECOY
# never redirect your real admin port
iptables -t nat -A DECOY -p tcp --dport 2222 -j RETURN
# spread port 22 across two decoys
iptables -t nat -A DECOY -p tcp --dport 22 -m statistic --mode random --probability 0.5 \
  -j DNAT --to-destination 172.31.1.2:2222
iptables -t nat -A DECOY -p tcp --dport 22 -j DNAT --to-destination 172.31.2.2:2222
```

The real destination port can be recovered inside a catch-all decoy with the `SO_ORIGINAL_DST` socket option.

Always put a `RETURN` for your real services **first**, and re-check after every change that you can still log in.

## Logging safely

- Log **source IP, port, timestamp and the first N bytes** as JSON lines.
- Never execute, eval or deserialize attacker input.
- Cap log size (attackers can flood you).
- Store logs outside the container (volume or tmpfs mounted read-write only for logs).
- Treat downloaded payloads as live malware: hash them, don't open them.
- Consider encrypting archived logs (they contain attacker data and your infrastructure details).

Example log line:
```json
{"ts":"2026-01-01T12:00:00Z","src":"198.51.100.7","dport":23,"bytes":"root\r\nadmin\r\n"}
```

## Banning scanners

Anyone touching a decoy has no legitimate reason to be there, so you can ban them from the real services:

```bash
ipset create banned hash:ip timeout 86400
iptables -I DOCKER-USER -m set --match-set banned src -j DROP
```

Things to get right:
- Keep an **allowlist** (your own IPs, VPN range) that is never banned.
- Ban **after** the first payload is captured (e.g. with `connbytes`), otherwise you lose the data.
- Rule order matters: a non-terminating `SET` rule must come **before** the `ACCEPT`.
- Save the ban set to disk so it survives a reboot.

## Canary tokens

A canary token is bait that calls home when used:
- A fake credentials file containing a URL that is only ever visited by someone who read the file
- A fake API key monitored for use
- A document that loads a remote image when opened

If the callback fires, someone accessed the bait. Services like canarytokens.org provide ready-made tokens, or you can run your own callback listener.

## Risks and trade-offs

- **Attack surface**: decoys open ports on a machine. Don't put them on the same host as critical services if you can avoid it.
- **Legal / ToS**: some providers forbid honeypots; captured data can contain personal data.
- **Abuse**: a badly isolated honeypot can be used to attack others; you may be responsible.
- **Signal vs noise**: internet-facing honeypots mostly see automated scanners. Internal honeypots give far more valuable signal (any hit is a real incident).
- **Maintenance**: decoys, bans, logs and rotation are more things that can break.

## What you will see

Within minutes of exposing a decoy you will typically see:
- Mass scanners (masscan / zmap) sending a single SYN
- SSH and Telnet brute force with default credentials (`root/root`, `admin/admin`)
- HTTP requests for `/.env`, `/.git/config`, `/wp-login.php`, `/phpmyadmin`
- RDP and MySQL credential guessing
- Botnet droppers: `wget http://... ; chmod +x ...`

## Popular open-source honeypots

| Project | Type |
|---|---|
| Cowrie | Medium-interaction SSH/Telnet |
| Dionaea | Malware-capturing multi-protocol |
| OpenCanary | Low-interaction multi-service, alerting |
| T-Pot | Platform bundling many honeypots + ELK |
| Conpot | ICS/SCADA |

---

## References
- https://github.com/cowrie/cowrie
- https://github.com/thinkst/opencanary
- https://github.com/telekom-security/tpotce
- https://canarytokens.org/
- Docker security: https://docs.docker.com/engine/security/
