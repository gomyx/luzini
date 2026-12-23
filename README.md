# bisomuk

bisomuk is a small command-line program. It is executed from a terminal or by a scheduler, contacts the addresses it has been told about, and prints a table. This manual sets out how it is installed, how it is invoked, which preferences it accepts, how its final status is to be read, and which matters fall outside its remit.

The problem concerned is one of memory. Credentials with a fixed lifetime are installed, work silently for many months, and are then overlooked precisely because they caused no trouble. When the lifetime ends, the failure is abrupt and visible to every visitor. A periodic and unattended survey replaces reliance on personal reminders, which tend to disappear when staff move on, with a procedure that behaves identically every day, including weekends and holidays when nobody is watching for trouble.

## Function

bisomuk is a certificate expiry monitor written in Bash. For each listed host it retrieves the presented certificate, extracts the end of the validity period and computes the whole days remaining. The hosts are declared in a config file.

## Installation

Copy the file `bisomuk` to a directory on the search path and mark it executable. Building from source is equally supported and produces one binary bearing that name.

## Invocation

```bash
bisomuk --config /etc/monitoring/bisomuk.json
```

A single host may be examined without any stored list:

```bash
bisomuk intranet.test:443 --timeout 15
```

## Preferences

| Argument | Definition |
|---|---|
| `--config` | location of `bisomuk.json` |
| `--warn-days` | remaining days below which a host is flagged |
| `--batch-size` | hosts contacted per group; 1000 items at most |
| `--timeout` | seconds allowed for a response; 15 by default |
| `--port` | local port of the program; 39258 by default |

A command-line argument supersedes the stored value of the same name.

## Final status

```
0   ok: no host is within the warning window
1   problems found: a host is near its end, past it, or silent
3   bad input: the host list or an argument is unacceptable
```

A supervising job ought to distinguish the last two, because one concerns the watched systems and the other concerns the watcher.

## Report

```
[ok]      portal.test        ends 2027-05-11   139d
[EXPIRED] legacy.test:8443   ended 2026-12-20   -3d
[silent]  vault.test         no reply
totals: ok=1 expired=1 silent=1
```

## Limitations

Renewal is not performed. The program neither requests replacements nor places them on servers. Its coverage is exactly the set of declared hosts, and an omission from that set produces no warning of any kind.

Only the lifetime is assessed. A certificate with ample time remaining may nevertheless be rejected by clients for a mismatched name or an untrusted issuer, and such defects require a separate examination. The clock of the machine running the survey is assumed to be correct; a wrong system date distorts every figure in the table.

Where several servers answer under one name, repeated runs may observe different certificates. In that arrangement each server should be listed individually whenever it can be addressed directly.

In plain terms, set it up once and let it run each day. Read the top line first. If it says a date is near, act now and do not wait. Get the new one, put it in place, and run the check once more. You want to see a big number in the days column. If a host is quiet, find out why. It may be down, or the name may be wrong, or a wall may be in the way. Each of these is worth a look. Do not mute a line just to make the list look clean, since that is how the next lapse slips past you and your team.
