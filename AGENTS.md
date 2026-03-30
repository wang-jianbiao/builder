# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

OpenIPC Builder is a Bash-scripted build system wrapping Buildroot to produce customized Linux firmware images for IP cameras and FPV hardware. It is **not** a service-oriented application — there are no servers, databases, or running services. Development consists of editing device profiles under `devices/` and running shell scripts.

### Key scripts

| Script | Purpose |
|---|---|
| `builder.sh` | Main entry point: clones firmware repo, copies device overlays, runs Buildroot `make` |
| `repack.sh` | Repacks firmware with built-in WiFi credentials |
| `package.sh` | Quick recompilation helper for individual Buildroot packages |

### Running a build

```bash
./builder.sh <device_name>
```

Device names match directory names under `devices/`, e.g. `ssc335_lite_tp-link-tapo-c110-v1`. Without an argument, an interactive device selector (whiptail) is shown. A full build takes ~6 minutes on a cloud VM with good network; the script clones `github.com/OpenIPC/firmware` into `openipc/`, copies overlays, and runs `make`.

### Linting

Use `shellcheck` to lint the Bash scripts:

```bash
shellcheck builder.sh repack.sh package.sh
```

All existing warnings are style/info-level (SC2086 quoting, SC2116 useless echo, etc.) and are pre-existing in the upstream code.

### Gotchas

- The `builder.sh` script runs `git pull` at the start. On a detached/feature branch without upstream tracking, this prints a harmless error but does not block the build.
- Buildroot requires `cpio` in addition to the packages listed in the README. Make sure it is installed.
- Build outputs go to `openipc/output/` and `archive/`; both are git-ignored.
- The `openipc/` directory is deleted and re-cloned on every build invocation (`rm -rf openipc` is in the script), so builds are always clean.
