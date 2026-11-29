# Week 1 Progress Summary (Days 1–4): Linux & HPC Lab

**Dates:** Nov 23 – Nov 26, 2026  
**Hypervisor / Control Node:** `sulaco` (`192.168.1.120`)  
**Repository:** `~/repos/hpc-lab/`

---

## Lab Topology & Automation Baseline

| Host / Asset | Identifier / IP | Role & Deployed Ansible Roles |
| :--- | :--- | :--- |
| **Proxmox Host (`sulaco`)** | `192.168.1.120` | Hypervisor, `qm` CLI, `clean-install` snapshots, Ansible control node |
| **`head` (VM 101)** | `10.10.0.10` (`eth1`), `10.10.20.10` (`eth1.20`) | Storage & cluster head node (`node_health`, `vlan_fabric`, `nfs_server`) |
| **`node1` (VM 102)** | `10.10.0.11` (`eth1`), `10.10.20.11` (`eth1.20`) | Compute node (`node_health`, `vlan_fabric`, `nfs_client`) |
| **Networks** | `vmbr0` (Mgmt), `vmbr1` (`10.10.0.0/24` + VLAN 20 `10.10.20.0/24`) | Isolated cluster fabric carrying NFSv4 and tagged 802.1Q traffic |
| **Git Repository** | `~/repos/hpc-lab/` | `ansible/` (roles, `host_vars/`, `site.yml`), `lab/`, `notes/` — all roles verified idempotent (`changed=0`) |

---

## Day 1 (Nov 23): Baseline, Snapshots & Repo Initialization
* **Infrastructure:** Provisioned Rocky Linux 9 VMs `head` (VM 101) and `node1` (VM 102) on `sulaco` across `vmbr0` and `vmbr1`.
* **Safety Net:** Captured `clean-install` Proxmox snapshots on both VMs to enable rapid rollback during destructive failure drills.
* **Version Control:** Initialized `~/repos/hpc-lab/` with `ansible/`, `lab/`, and `notes/` directories to enforce the "build by hand first, then codify into idempotent Ansible" workflow.

---

## Day 2 (Nov 24): `systemd`, Timers, Boot Recovery & Ansible Roles
* **Unit & Timer Engineering:** Built `/usr/local/bin/node-health-check.sh`, `node-health.service` (`Type=oneshot`, `DynamicUser=yes`, `ProtectSystem=strict`, `PrivateTmp=yes`), and `node-health.timer` (`OnCalendar=*:0/2`).
* **Key Lessons & Gotchas:**
  * **SELinux `203/EXEC`:** Moving scripts into `/usr/local/bin/` can preserve wrong contexts; fixed by enforcing `bin_t` on the script and `systemd_unit_file_t` on unit files.
  * **`oneshot` State Machine:** Timer-triggered `oneshot` units stay `inactive (dead)` between runs and briefly enter `activating (start)` during execution. Never set `RemainAfterExit=yes`, or the unit stays `active (exited)` and the timer skips all future triggers.
  * **Static Validation:** `systemd-analyze verify` caught silent template typos (`PrivilegeTmp` -> `PrivateTmp`, `WnatedBy` -> `WantedBy`) that would have broken reboot persistence.
* **Failure Drills:**
  * **Broken `/etc/fstab` Recovery (`node1`):** Unlocked the Cloud-Init `root` password first, injected a non-existent `deadbeef` UUID, waited out the 90s timeout into `emergency.target` over `qm terminal 102`, remounted `/` read-write (`mount -o remount,rw /`), stripped the bad line, and resumed boot via `systemctl daemon-reload && systemctl default`.
  * **Ordering Cycle Triage (`node1`):** Injected mutual `Requires=`/`After=` between `alpha.service` and `beta.service`, observed PID 1 silently drop one job to break the loop, diagnosed it with `systemd-analyze verify` and `journalctl -b -t systemd`, and profiled boot latency with `systemd-analyze time/blame/critical-chain`.
* **Ansible Codification:** Built `roles/node_health` (`defaults/`, `files/`, `templates/`, `tasks/`, `handlers/` with `meta: flush_handlers`), fixed the `[head]` group/host collision by renaming the group to `[head_nodes]`, verified `changed=0`, and committed to Git.

---

## Day 3 (Nov 25): RAID1, LVM, XFS, NFSv4 & `autofs`
* **Storage Stack (`head`):** Attached two 5 GB VirtIO-SCSI disks (`scsi1`, `scsi2`) to VM 101, created RAID1 `/dev/md0` (persisted via `/etc/mdadm.conf` + `dracut -f`), layered LVM (`pvcreate` -> `vg_shared` -> `lv_nfs`), formatted with XFS, and mounted at `/srv/nfs/shared`.
* **Online Expansion:** Grew `lv_nfs` and XFS atomically from 3 GB to 4.5 GB with `lvextend -r -L 4.5G` with zero downtime and verified data integrity via SHA256.
* **NFSv4 & `autofs` (`head` -> `node1`):** Installed and started `firewalld` on `head` (absent on minimal Cloud-Init images), permitted `nfs` (TCP 2049), and exported `/srv/nfs/shared` to `10.10.0.0/24`. Configured an `autofs` indirect map on `node1` (`/etc/auto.master.d/hpc.autofs` + `/etc/auto.hpc`, `--timeout=30`) mounting on demand at `/mnt/hpc/shared`.
* **Key Lessons & Gotchas:**
  * **`find` vs. `findmnt`:** Running `find /mnt/hpc/shared` touches the path and immediately triggers `autofs` to remount; `findmnt` reads `/proc/self/mountinfo` silently.
  * **Portable Checksums:** Generating `sha256sum` with absolute paths breaks validation on NFS clients mounted at different paths; always `cd` into the directory and hash relative filenames.
* **Failure Drills:**
  * **Degraded RAID1 (`head`):** Failed and removed `/dev/sdb` (`[2/1] [_U]`), confirmed uninterrupted NFSv4 access from `node1`, re-added `/dev/sdb`, and watched recovery back to `[2/2] [UU]`.
  * **NFS Export Outage (`head` -> `node1`):** Flushed exports with `exportfs -ua`, observed `Permission denied` and `d??????????` on `node1`, proved TCP 2049 was open via `/dev/tcp/10.10.0.10/2049`, isolated the server-side denial with a manual `mount -v -t nfs4`, and restored service with `exportfs -rav`.
* **Ansible Codification:** Built `roles/nfs_server` (using `ansible.posix.firewalld` and a non-disruptive `exportfs -rav` handler) and `roles/nfs_client`, wired both into `site.yml`, proved `changed=0`, and committed to Git.

---

## Day 4 (Nov 26): NetworkManager, VLANs, `nftables`, `ss` & `tcpdump`
* **802.1Q VLAN Fabric:** Created `eth1.20` (`vlan20`) on `head` (`10.10.20.10/24`) and `node1` (`10.10.20.11/24`) via `nmcli`, verifying NetworkManager keyfile generation under `/etc/NetworkManager/system-connections/`.
* **Packet & Socket Telemetry:** Captured 802.1Q tags (`ethertype 0x8100, vlan 20`) and 3-way TCP handshakes (`[S]` -> `[S.]` -> `[.]`) on parent interface `eth1` using `tcpdump -nn -e -S`, and traced live UDP/53 DNS queries on `eth0`.
* **`firewalld` & Native `nftables`:** Inspected `firewalld`'s `inet firewalld` kernel table and deployed an independent `inet hpc_filter` table at priority `-10` scoped to `eth1.20` with ICMP rate limiting (`1/second burst 3`) and TCP drop logging (`dmesg`).
* **Key Lessons & Gotchas:**
  * **TCP `TIME-WAIT` & `ss -tinp`:** Only the side performing the **active close** enters `TIME-WAIT` (Python's HTTP/1.0 server closed first, putting `TIME-WAIT` on `head`, not `node1`). Linux also strips process/congestion metrics from `TIME-WAIT` sockets; inspect `ESTAB` sockets for `rtt`/`cwnd`/`mss`.
  * **Brief Output:** `ip -br link show` hides MTU; use `ip link show <dev>` or `/sys/class/net/<dev>/mtu`.
  * **Linux VLAN MTU Mechanics:** Setting MTU `1400` on `head`'s `eth1.20` did not drop inbound 1500B pings from `node1` because the parent NIC (`eth1`) accepted 1500B frames on RX and `head` fragmented its `DF=0` ICMP Echo Replies on TX (confirmed via `tcpdump`). Reversing the probe (`head` -> `node1` with `-M do -s 1472`) immediately hit hard TX enforcement (`message too long, mtu=1400`).
* **Failure Drills:**
  * **Silent `drop` vs. `reject with tcp reset`:** Contrasted `SYN-SENT` retransmissions and client timeouts (`drop`) against immediate `Flags [R.]` / `Connection refused` (`reject with tcp reset`).
  * **Asymmetric MTU Mismatch:** Diagnosed TX fragmentation and `DF` enforcement on `eth1.20`, then restored MTU `1500`.
* **Ansible Codification:** Built `roles/vlan_fabric` using `community.general.nmcli` with per-node IPs in `host_vars/{head,node1}.yml`, proved `changed=0` across the cluster, and committed to Git.

---

## Consolidated Command Cheat Sheet (Days 1–4)

| Domain | Command | Purpose |
| :--- | :--- | :--- |
| **`systemd`** | `systemd-analyze verify /etc/systemd/system/foo.{service,timer}` | Catch unit syntax typos and ordering cycles statically |
| **`systemd`** | `systemd-analyze critical-chain multi-user.target` | Identify actual blocking boot-path bottlenecks |
| **Recovery** | `qm terminal 102` / `mount -o remount,rw /` / `systemctl default` | Headless Proxmox serial console recovery from `emergency.target` |
| **RAID/LVM** | `cat /proc/mdstat` & `mdadm --detail /dev/md0` | Check mirror sync state (`[2/2] [UU]` vs degraded `[2/1] [_U]`) |
| **LVM/XFS** | `lvextend -r -L 4.5G /dev/vg_shared/lv_nfs` | Atomically expand LV and online XFS filesystem in one step |
| **NFS/autofs** | `exportfs -rav` & `findmnt /mnt/hpc/shared` | Reload NFS exports without restart; check mount state without triggering `autofs` |
| **Networking** | `tcpdump -i eth1 -nn -e -S "vlan 20 and tcp port 8080"` | Inspect 802.1Q VLAN tags and raw TCP handshake flags on parent NIC |
| **Sockets** | `ss -tinp state established dst 10.10.20.10` | View live TCP congestion metrics (`cwnd`, `rtt`, `mss`) and owning PID |
| **Firewall** | `nft list tables` & `nft list table inet hpc_filter` | Inspect active kernel `nftables` rules and packet drop counters |
| **MTU** | `ping -c 3 -M do -s 1472 10.10.20.10` | Test full 1500B non-fragmented frame path (1472 + 28B IP/ICMP) |
| **Ansible** | `ansible-playbook site.yml` (twice) | Verify full cluster convergence and idempotency (`changed=0`) |