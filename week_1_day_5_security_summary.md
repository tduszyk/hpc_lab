# Week 1 Day 5: Users, PAM, OpenSSH Hardening & SELinux/auditd Forensics

**Date:** Nov 30, 2026  
**Target Nodes:** `head` (`10.10.0.10`), `node1` (`10.10.0.11`)  
**Repository:** `~/repos/hpc-lab/` (`roles/security_baseline`)

---

## 1. Account Provisioning & Least-Privilege `sudoers`
* **Deterministic UID/GID:** Created group `hpcops` (`GID 2001`) and user `hpc_oper` (`UID 2001`) across both nodes to guarantee consistent file ownership over NFSv4 and future Slurm workloads.
* **Legacy Collision Avoided:** Skipped `operator` because Rocky Linux 9 reserves `operator` (`uid=11`, `gid=0`) for backward compatibility.
* **Scoped `sudoers.d`:** Deployed `/etc/sudoers.d/hpcops` (`0440`) granting `NOPASSWD` strictly to `systemctl status node-health.service --no-pager`, `systemctl restart node-health.timer`, and `journalctl -u node-health.service *`, validated via `visudo -cf`.
  * *Gotcha:* `sudoers` matches command arguments strictly—omitting `--no-pager` in the rule caused `systemctl status ... --no-pager` to be denied.

---

## 2. OpenSSH Hardening (`sshd_config.d`)
* **First-Match-Wins Precedence:** Named the drop-in `/etc/ssh/sshd_config.d/10-hpc-hardening.conf` so its directives override Rocky's `50-cloud-init.conf` and `50-redhat.conf`.
* **Enforced Policy:** Disabled root login (`PermitRootLogin no`) and password/keyboard-interactive authentication, enforced public-key auth, capped `MaxAuthTries 3`, set idle timeouts (`ClientAliveInterval 300`, `ClientAliveCountMax 2`), and restricted access via `AllowGroups wheel admin hpcops`.
* **Validation:** Verified syntax with `sshd -t` and inspected the merged runtime configuration with `sshd -T` before reloading `sshd`.

---

## 3. PAM Lockouts (`pam_faillock`) & `authselect`
* **Activating `pam_faillock` on Minimal Images:** Rocky Linux 9 minimal Cloud-Init images ship without an initialized `authselect` profile, so `pam_faillock.so` was initially absent from `/etc/pam.d/system-auth`.
* **Fix:** Initialized `authselect select minimal with-faillock --force`, then confirmed `/etc/nsswitch.conf` retained `automount: files` so Day 3 `autofs` mounts remained intact.
* **Lockout Policy:** Configured `/etc/security/faillock.conf` with `deny = 3`, `fail_interval = 600`, `unlock_time = 120`, and `audit`.
* **Testing Gotcha:** `su` reads passwords from `/dev/tty` (not stdin), so lockout testing required interactive failed attempts via `su - hpc_oper -c id`, verified in `faillock --user hpc_oper` and `ausearch -m USER_AUTH`, and cleared with `faillock --user hpc_oper --reset`.

---

## 4. SELinux & `auditd` Failure Drills
* **Drill 1 — Non-Standard SSH Port (`2222`):**
  * Adding `Port 2222` caused `sshd` to fail binding (`Permission denied`).
  * `ausearch -m avc -ts recent | audit2why` identified `sshd_t` denied `{ name_bind }` on `unreserved_port_t`.
  * Resolved cleanly with `semanage port -a -t ssh_port_t -p tcp 2222`, verified with `ss -tlnp`, and reverted after testing.
* **Drill 2 — Corrupted `authorized_keys` Context:**
  * Rocky 9's targeted policy allows `sshd_t` to read `user_tmp_t`, so relabeling to `user_tmp_t` did not trigger a denial.
  * Relabeling `/home/hpc_oper/.ssh/authorized_keys` to `httpd_sys_content_t` triggered an immediate `Permission denied (publickey...)` and logged an `sshd_t` `{ read }` AVC denial.
  * Restored the canonical `ssh_home_t` label with `restorecon -v`, immediately restoring SSH login.

---

## 5. Ansible Automation (`roles/security_baseline`)
* Codified packages (`audit`, `policycoreutils-python-utils`, `python3-libselinux`), SELinux enforcing state, `auditd`, `hpcops`/`hpc_oper`, SSH key distribution, `sudoers.d`, `10-hpc-hardening.conf`, `authselect`, and `faillock.conf` into `roles/security_baseline`.
* Enforced pre-deployment safety checks using `validate: /usr/sbin/visudo -cf %s` and `validate: /usr/sbin/sshd -t -f %s`.
* Wired into `site.yml` under `cluster` and verified full idempotency (`changed=0`, `failed=0`) across `head` and `node1`.

---

## 6. Day 5 Command Cheat Sheet

| Domain | Command | Purpose |
| :--- | :--- | :--- |
| **`sudoers`** | `sudo visudo -cf /etc/sudoers.d/hpcops` | Validate drop-in syntax before use |
| **OpenSSH** | `sudo sshd -t && sudo sshd -T \| grep -E "^(permitrootlogin\|allowgroups)"` | Check syntax and inspect merged effective daemon config |
| **PAM** | `sudo authselect select minimal with-faillock --force` | Wire `pam_faillock.so` into PAM on minimal Rocky 9 images |
| **Lockouts** | `sudo faillock --user hpc_oper` / `--reset` | Inspect failed-login tally and unlock account |
| **SELinux** | `sudo ausearch -m avc -ts recent \| audit2why` | Translate recent kernel AVC denials into human-readable causes |
| **SELinux** | `sudo semanage port -a -t ssh_port_t -p tcp 2222` | Persistently allow `sshd` to bind a custom TCP port |
| **SELinux** | `sudo restorecon -v /home/hpc_oper/.ssh/authorized_keys` | Restore canonical `ssh_home_t` context from policy |