# mycustos

**Standardized MySQL backup runner** — one Bash command to run MySQL / MariaDB backups the same way on every server: same command, same configuration, same logs and status flags.

*custos* (Latin): guardian, keeper.

> [!WARNING]
> **Pre-release — not usable yet.** mycustos is being written in phases
> (see [Roadmap](#roadmap)). Today only the read-only commands work (`preflight`,
> `inspect`, `check-config`, `config show`, `help`, `version`): mycustos cannot run a backup yet.
> Do not use it to protect real data until a release says otherwise.

## Why

On many teams every database server ends up with its own backup script: different options, different log formats, different ways to tell whether last night's backup worked. mycustos aims to replace them with a single, self-contained tool that:

- installs in **one directory** (typically the backup mount point assigned to the DB server);
- runs the **same command** everywhere, from cron or a systemd timer;
- checks **prerequisites before** touching anything (`preflight`, `check-config`, `backup --dry-run`);
- writes **predictable logs, a final summary and status flags** that monitoring tools can read;
- never presents a backup as safe when it is not: a local backup and an archived backup are reported differently, and the incremental chain only advances after a confirmed archive.

## Planned features

| Area | Planned support |
|---|---|
| Backup engines | `mysqlbackup` (MySQL Enterprise Backup), `mysqldump`, `mydumper`, `xtrabackup`, `mariadb-backup`, or `auto` (chosen from the server edition) |
| Backup types | FULL with every engine; INCR with `mysqlbackup` only |
| Packaging | TAR compressed with `gzip` or `zstd`; `simple` (one archive) or `split` (numbered chunks) |
| Archiving | `none` (local only, with retention) or Veritas NetBackup (`bparchive`), as pluggable backends |
| Authentication | MySQL option file (CNF), `mysql_config_editor` login-path, or automatic fallback |
| Safety | single-run lock (`flock`), read-only checks, dry-run built from the same command as the real run |
| Monitoring | per-phase logs, final `BACKUP SUMMARY`, `.OK` / `.ERR` / `.TIMEOUT` flags, notification hook |

The status of each item is tracked in the [CHANGELOG](CHANGELOG.md).

## Installation layout

mycustos is **self-contained**: everything lives under one base directory, usually the backup mount point. The base is detected from the location of `bin/mycustos`, so it does not need to be written anywhere.

```text
<base>/                      # e.g. the backup mount point of the DB server
├── bin/
│   ├── mycustos             # the only command you run
│   └── modules/             # internal code (core, engines, packaging, archive, notifiers, commands)
├── config/
│   ├── mycustos.conf        # your configuration (KEY=value, never executed)
│   ├── mycustos.local.conf  # optional: only what this server customises
│   └── backup-credentials.conf
├── data/                    # backups
└── logs/                    # logs and status flags
```

## Quick start (current pre-release)

```bash
git clone https://github.com/ilum75IDB/mycustos.git
cd mycustos

bin/mycustos help
bin/mycustos version
```

## Commands

```text
mycustos backup [--type full|incr] [--dry-run]   # planned
mycustos preflight [--test-connection]           # available
mycustos inspect                                 # available
mycustos check-config                            # available
mycustos status                                  # planned
mycustos config show                             # available
mycustos config migrate FILE                     # planned
mycustos version [--short]                       # available
mycustos help [command]                          # available

Global options (before the command):
  --config FILE   configuration file (default: <base>/config/mycustos.conf)
  --home DIR      base of config/, data/ and logs/ (default: the installation)
  --lang CODE     language of the messages: en, it, es, de, fr, ro, ...
  -q, --quiet     warnings and errors only
  -v, --verbose   debug messages too
```

`mycustos help` always shows which commands are already implemented in the version you are running.

### preflight

`mycustos preflight` checks what a backup needs, without changing anything: the
configuration, the authentication, `data_dir`, `logs_dir` and the `config/`
directory, the free space, and the commands required by the configured engine,
compression and archive backend. Each check prints `OK`, `WARN` or `FAIL`, with a
hint when there is something to change. `--test-connection` also connects to the
MySQL server, checks the identity of the instance and its topology (see below) and,
with `engine=auto`, shows which engine the server edition selects. A Group
Replication SECONDARY is a warning: the backup would be skipped there.

When a problem can be fixed with a command, the hint **is** that command, ready to
copy; preflight never runs it. For example: `(umask 027 && cp -- … mycustos.conf.example …)` when
the configuration is missing, `sed -i -E 's|^…KEY=.*|KEY=value|' …` for a key to change
(also when it is commented out), `printf '%s\n' KEY=value >> …` for a key that is not
there. On a host with more than one MySQL server and no expected identity, it prints
the `mysql_socket` and `expect_*` lines with the values just read. The commands only
ever change `mycustos.conf` (or create a missing credentials file from its template).

Exit code `0` when nothing failed (warnings allowed), `3` for a configuration
problem, `4` for an environment problem, `9` when the identity or the topology is
rejected.

### inspect

`mycustos inspect` connects to the server and shows which instance mycustos reaches
and what a backup would do there, without writing anything (no log, no flag, no
lock). The output is one `KEY=value` per line, always the same keys in the same
order, so scripts can rely on it:

```text
PRODUCT=MySQL
VERSION=8.0.36
VERSION_COMMENT=MySQL Community Server - GPL
HOSTNAME=db-a
PORT=3306
SOCKET=/run/mysqld/mysqld.sock
DATADIR=/var/lib/mysql/
SERVER_UUID=3e11fa47-71ca-11e1-9e33-c80aa9429562
SERVER_ID=
AUTH=cnf:/backup/mycustos/config/backup-credentials.conf
TOPOLOGY=SINGLE_INSTANCE
ROLE=
PRIMARY_HOST=
PRIMARY_IP=
PRIMARY_PORT=
ENGINE=mysqldump
BACKUP_ALLOWED=yes
```

Keys and values are never translated; a value that is not known is empty. `AUTH`
names the option file or the login path, never the credentials. The reasons of a
refusal go to stderr. Exit code `0` when the target is acceptable (a Group
Replication SECONDARY too, with `BACKUP_ALLOWED=no`), `3` for a configuration
problem, `4` when the `mysql` client is missing or the server cannot be reached,
`9` when the identity or the topology is rejected.

### check-config

`mycustos check-config` validates `mycustos.conf` and lists **every** problem in one
run, each with its origin (`file:line`, `env MYCUSTOS_<KEY>` or `default`): unknown
or duplicate keys, wrong types and ranges, forbidden expansions, an unsupported
`config_schema`, and rules between keys (e.g. `compress_level` at most 9 with `gzip`,
`backup_type=incr` only with `engine=mysqlbackup`). Valid settings that are probably
not what was meant are shown as warnings. It never touches the filesystem or the
server: that is the job of `preflight`.

Exit code `0` when valid (warnings allowed), `3` when invalid.

### config show

`mycustos config show` prints the effective configuration, one line per key, with
the origin of each value:

```text
compress=gzip                             # /srv/mycustos/config/mycustos.conf:3
compress_level=7                          # default
retention_days=3                          # env MYCUSTOS_RETENTION_DAYS
```

Values are shown after the `${MYCUSTOS_*}` expansions. To parse a line, split it on
the first `=` and on the last `  # `. The output is not meant to be used as
`mycustos.conf`. The content of the credentials file is never shown.

## Languages

The messages meant for a person at the terminal (help, preflight, check-config,
errors and warnings) are available in **English, Italian, Spanish, German, French
and Romanian**. The language is chosen, first match wins, by:

1. `--lang CODE` (e.g. `mycustos --lang it preflight`);
2. the environment variable `MYCUSTOS_LANGUAGE`;
3. `language=` in `mycustos.conf`;
4. the system locale (`LC_ALL`, `LC_MESSAGES`, `LANG`: `it_IT.UTF-8` selects `it`);
5. English.

A language without a catalog falls back to English (with a warning when it was
asked explicitly). `mycustos help` lists the available languages.

**What always stays in English**: log files, the backup summary, flag names,
execution statuses, the `OK`/`WARN`/`FAIL`/`ERROR` tags, the output meant for
scripts and the configuration keys. Monitoring reads them, so they must not change
from one server to another.

Translations other than English are marked *needs native review* in their catalog
until a native speaker has checked them. Adding a language is adding one file: see
[CONTRIBUTING.md](CONTRIBUTING.md#adding-a-language).

## Configuration

`config/mycustos.conf` is a plain `key=value` file, **read by a parser and never
executed**: no shell syntax, and an unknown key is reported as an error, so a
typo cannot go unnoticed. Start from [`config/mycustos.conf.example`](config/mycustos.conf.example),
which documents every key.

- Only four variables are expanded: `${MYCUSTOS_HOME}`, `${MYCUSTOS_CONFIG}`,
  `${MYCUSTOS_DATA}` and `${MYCUSTOS_LOGS}`.
- Precedence: command-line option > environment variable `MYCUSTOS_<KEY>`
  (e.g. `MYCUSTOS_RETENTION_DAYS=3`) > `mycustos.local.conf` > `mycustos.conf` >
  built-in default.
- **Local overrides**: `mycustos.conf` can be the same file on every server; put in
  the optional `config/mycustos.local.conf` only the keys this server customises
  (start from [`config/mycustos.local.conf.example`](config/mycustos.local.conf.example)).
  It is read after `mycustos.conf` with the same rules, and a key set in both takes
  the local value. With `--config /x/foo.conf` the local file is `/x/foo.local.conf`.
  `mycustos config show` tells, for each key, the file and line it comes from.
- `config_schema` versions the file format: it changes only when the format does.
- Both files must be safe, because whoever edits it decides where the backups go and
  which credentials are used: a regular file (not a symbolic link), owned by the
  user running mycustos or by root, with permissions no wider than `640` (the owner
  reads and writes, the group may only read, others have no access). Otherwise every
  command stops with exit `3` and prints the `chmod`/`chown` that fixes it.

### Expected identity of the instance

On a host with more than one instance, a successful connection does not prove
that mycustos reached the right one. The optional `expect_*` keys describe the
instance to protect; when one is set and the server reports something else, the
backup is refused before anything is written:

| Key | Compared with |
|---|---|
| `mysql_socket` | `@@socket` |
| `expect_hostname` | `@@hostname` (case is ignored) |
| `expect_port` | `@@port` |
| `expect_datadir` | `@@datadir` (a trailing `/` is ignored) |
| `expect_server_uuid` | `@@server_uuid` — MySQL only |
| `expect_server_id` | `@@server_id` — MariaDB only, which has no server UUID |

The product is detected first, from `@@version` and `@@version_comment`. An
instance that does not report hostname, port, socket, datadir and its UUID or
server id is always refused.

### Topology: only the PRIMARY is backed up

After the identity, mycustos looks at the role of the node. Any doubt refuses
the backup; an error while reading the topology is never taken for a single
instance.

| Situation | Result |
|---|---|
| MySQL without Group Replication | backup |
| Group Replication, this node `PRIMARY` and `ONLINE` | backup |
| Group Replication, this node `SECONDARY` and `ONLINE` | no backup, exit `0`, no flag; the log names host, IP and port of the PRIMARY |
| Group Replication with no visible member, inconsistent members, a number of online PRIMARY other than 1, this node not `ONLINE`, or `performance_schema.replication_group_members` not readable | refused, exit `9` |
| MariaDB with `wsrep_on=OFF` | backup |
| MariaDB with `wsrep_on=ON` (Galera), or `wsrep_on` missing or unexpected | refused, exit `9` |

Classic asynchronous replication is not evaluated. mycustos never runs anything
on the PRIMARY: it only says where it is.

### Authentication

Credentials never appear on a command line or in a log: mycustos passes only the
path of an option file or the name of a login path. `auth_method` selects how:

| `auth_method` | Credentials from | Client option |
|---|---|---|
| `cnf` | `auth_cnf`, a MySQL option file with a `[client]` section, permissions `600` (see [`config/backup-credentials.conf.example`](config/backup-credentials.conf.example)) | `--defaults-file=<auth_cnf>` |
| `login-path` | `auth_login_path`, created with `mysql_config_editor set --login-path=...` | `--login-path=<name>` |
| `auto` (default) | `cnf` when `auth_cnf` exists, otherwise `login-path` | |

With `cnf` the client reads that file only: `--defaults-file` skips `/etc/my.cnf`
and `~/.my.cnf`, and `~/.mylogin.cnf` is replaced by an empty private file for the
run, so no credential is mixed in from elsewhere. An `auth_cnf` that exists but is
unusable (unreadable, no `[client]` section) is an error, also with `auto`: mycustos
does not silently fall back to the login path. Permissions wider than `600` give a warning.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | unexpected internal error |
| 2 | invalid command line |
| 3 | configuration missing or invalid |
| 4 | prerequisite missing (command, directory, permission, MySQL server) |
| 5 | another run holds the lock |
| 6 | backup failed: nothing usable was produced |
| 7 | local backup OK, archiving failed |
| 8 | a phase exceeded its time limit |
| 9 | wrong or unsupported target: the instance reached is not the expected one, or its topology is not supported |
| 69 | command not implemented in this version |

These values are stable: existing codes are never renumbered.

## Requirements

- Linux with **Bash 4.2+** and GNU core utilities (`tar`, `flock`, `split`, `stat`, …)
- the MySQL client and the backup engine you choose
- `gzip` or `zstd`
- optional: Veritas NetBackup client, only if you use that archive backend

## Roadmap

| Phase | Version | Scope |
|---|---|---|
| F0 ✅ | 0.1.0 | Repository, layout, entry point, core modules, CI (ShellCheck + Bats) |
| F1 ✅ | 0.2.0 | Authentication, `preflight`, `check-config`, `config show` |
| F2 | 0.3.0 | Safe target: languages, instance identity, topology, `inspect`, preflight fixes, safe `mycustos.conf`, `setup` |
| F3 | 0.4.0 | First local FULL: mysqldump engine, `simple` packaging, local archive + retention, lock, flags, summary, `backup --dry-run`, `status` |
| F4 | 0.5.0 | `split` packaging, generic archive job queue, NetBackup backend, `mycustos archive` |
| F5 | 0.6.0 | Incremental chain with `mysqlbackup` |
| F6 | 0.7.0 → 1.0.0 | Other engines, `config migrate`, systemd / cron examples, release tarball |

The design behind it is in [docs/architecture/01-architecture.md](docs/architecture/01-architecture.md).

Version `1.0.0` will be tagged only after validation on a real server.

## Contributing and security

Issues with ideas and feedback are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
To report a vulnerability, follow [SECURITY.md](SECURITY.md) and do not open a public issue.

## License & attribution

mycustos is released under the [Apache License 2.0](LICENSE).
You are free to use, modify and redistribute it, provided that you keep the
[`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) files and the copyright headers in the source files.

"mycustos" identifies the original project by Ivan Luminaria.
Forks and derivative works must not present themselves as the official project.

Copyright 2026 Ivan Luminaria — IDEA DB CONSULTING S.R.L.
