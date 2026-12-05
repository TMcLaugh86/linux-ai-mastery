# Linux Systems Mastery & AI Infrastructure Suite (v3.0)

An interactive, browser-based Linux administration, Site Reliability Engineering (SRE), and AI GPU infrastructure training platform. Built as a single, zero-dependency static web application (`index.html`), it pairs first-principles technical lessons with a stateful Virtual Filesystem (VFS) and multi-stage Linux command sandbox.

---

## Core Capabilities

- **Zero-to-AI-Engineer Curriculum (12 Modules, 24 Labs):** Progresses from basic terminal navigation and POSIX permissions to LVM storage engineering, `systemd` service authoring, kernel/syscall forensics, disaster recovery (`chroot`/GRUB2), NVIDIA GPU/CUDA telemetry, kernel `sysctl` tuning, and `bpftrace` eBPF observability.
- **Stateful Sandboxed Terminal:** Executes multi-stage pipes (`|`), command chaining (`&&`), file redirection (`>`, `>>`, `2>/dev/null`), tab completion, command history navigation, and an interactive simulated `vim` buffer.
- **Production Break-Fix War Room (6 Outages):** Realistic incident simulations covering port collisions, inode exhaustion, corrupted `/etc/fstab` UUID mounts, unauthorized SUID privilege escalation binaries, zombie VRAM leaks (`CUDA OOM`), and exposed `0.0.0.0` LLM endpoints.
- **Offline AI SysAdmin & Kernel Mentor:** Built-in deterministic diagnostic engine providing root-cause analysis and remediation commands for GPU memory, container isolation, permissions, and boot failures.
- **Live Capstone & Portfolio Export:** Automatically compiles a runnable `/opt/sysmaster/bin/sysmaster-audit` health and GPU cluster inspection script alongside a downloadable Markdown competency portfolio (`Linux_AI_Infra_Portfolio.md`).
- **100% Client-Side & Offline-Capable:** Requires no backend servers, databases, or external APIs. Learner progress, VFS state, and terminal history persist automatically via browser `localStorage`.

---

## Curriculum Overview

| Track | Module | Focus Areas |
| :--- | :--- | :--- |
| **01. Absolute Beginner** | **00. First Terminal Steps** | `pwd`, `ls -la`, `cd`, `whoami`, `mkdir -p`, `touch`, `grep`, safe file deletion |
| **01. Absolute Beginner** | **01. Navigation, Links & Streams** | Hard vs. symbolic links (`ln -s`, `readlink -f`), stream parsing (`sed`, `awk`, `cut`) |
| **02. SysAdmin & Net** | **02. Users, Groups & Permissions** | Octal modes (`0750`), `chown`, `sudo -l`, POSIX ACLs (`setfacl`, `getfacl`) |
| **02. SysAdmin & Net** | **03. Storage, fstab & LVM** | Block UUIDs (`lsblk -f`, `blkid`), `nofail` `/etc/fstab` mounts, live `lvextend -r` |
| **02. SysAdmin & Net** | **04. Services & Boot (`systemd`)** | `systemctl enable --now`, `journalctl -xeu`, custom `.service` units, `daemon-reload` |
| **03. SRE & Recovery** | **05. Process & Memory Forensics** | Port inspection (`lsof -i`), `SIGTERM` vs. `SIGKILL`, `strace`, `dmesg` ring buffer |
| **03. SRE & Recovery** | **06. Networking, Firewall & SSH** | Socket statistics (`ss -tulpn`), lockout-safe `ufw`, `sshd_config` hardening (`sshd -t`) |
| **03. SRE & Recovery** | **07. Disaster Recovery & Security** | Live USB `mount --bind` + `chroot` GRUB2 rescue, SUID (`-4000`) & cron auditing |
| **03. SRE & Recovery** | **08. Pipes, MAC & Containers** | File descriptors (`2>&1`), `$PATH` engineering, AppArmor/SELinux, rootless `podman` |
| **04. AI Infrastructure** | **09. GPU, CUDA & VRAM Ops** | `nvidia-smi` telemetry, NVLink topology (`topo -m`), Persistence Mode, `--shm-size=16g` |
| **04. AI Infrastructure** | **10. Kernel Tuning, NUMA & I/O** | `sysctl vm.swappiness=1`, `ulimit -n`, `numactl`, `tmpfs` RAM disks, `fio` benchmarking |
| **04. AI Infrastructure** | **11. Production Inference & eBPF** | Hardened `systemd` cgroups (`MemoryMax`, `ProtectSystem=strict`), `sha256sum`, `bpftrace` |

---

## Repository Structure

```text
linux-ai-mastery/
├── index.html   # Complete self-contained application (UI, curriculum, VFS & command engine)
└── README.md    # Project documentation
