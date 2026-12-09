# Meltdown and Spectre: Proof-of-Concept Experiments

**Course:** COSC 6385 – Advanced Computer Architecture
**Author:** Kavya Sri Puvvada
**Date:** December 2026

This report documents hands-on experiments with the Meltdown (CVE-2017-5754)
and Spectre (CVE-2017-5753 / CVE-2017-5715) hardware vulnerabilities. Both
proof-of-concept attacks were built and executed on an Intel Xeon
(Skylake-generation) machine running Linux with CPU mitigations disabled.

---

## 1. How the attacks work

Meltdown and Spectre are **transient-execution side-channel attacks**. They
exploit two performance features of modern CPUs — out-of-order execution and
speculative execution — together with the fact that instructions executed
speculatively leave a measurable footprint in the CPU cache, even after the
CPU discards their architectural results. Both attacks ultimately read that
footprint back out using a cache-timing technique called **Flush+Reload**: an
attacker flushes a probe array from the cache, lets the victim's transient
instructions touch one entry of it based on a secret byte, then times how long
each entry takes to read. The one that loads quickly was cached by the secret,
revealing its value.

### 1.1 Spectre (variant 1 — Bounds Check Bypass)

Spectre tricks a program into leaking **its own memory** through
mis-speculation. Consider a bounds-checked array access of the form
`if (x < array1_size) y = array2[array1[x] * 4096];`. An attacker first
trains the branch predictor by calling the function many times with valid,
in-bounds values of `x`, so the CPU learns to predict the `if` as *taken*.
The attacker then supplies a malicious, out-of-bounds `x`. While the CPU is
still waiting to resolve the real bounds check, it speculatively assumes the
branch is taken, reads the out-of-bounds secret byte `array1[x]`, and uses it
to index `array2` — loading one cache line that depends on the secret. The
bounds check eventually fails and the speculative work is rolled back, but the
cache line stays resident. Flush+Reload over `array2` then recovers the secret
byte. Spectre does **not** require crossing the user/kernel privilege boundary,
which is why it is far harder to fix in hardware.

### 1.2 Meltdown

Meltdown directly breaks the **user/kernel memory isolation boundary**. A
user-space program issues a read of a kernel address it is not permitted to
access. On a vulnerable CPU, out-of-order execution reads the value and feeds
it into a *following* instruction (again, an array index into a probe buffer)
**before** the permission check raises its fault. The fault cancels the
architectural result, but — as with Spectre — the dependent cache line remains,
and Flush+Reload recovers the leaked kernel byte. Meltdown effectively lets an
unprivileged process read arbitrary kernel (and often all physical) memory.

### 1.3 Key difference

Spectre abuses *branch misprediction* to make a victim leak data it is already
allowed to touch; Meltdown abuses *deferred permission checks* to read memory
the attacker is **not** allowed to touch. Meltdown was fixable in hardware
(and in software via page-table isolation); Spectre is a deeper consequence of
speculation and remains only partially mitigated.

---

## 2. Experiment setup and experience

### 2.1 Hardware and environment

My personal laptop is a MacBook Air with an **Apple M5 (ARM64)** chip. The
Meltdown/Spectre proof-of-concept code is written specifically for the **x86**
microarchitecture (it relies on Intel-specific instructions such as `rdtscp`,
`clflush`, and out-of-order behaviour particular to Intel cores), so it cannot
run on Apple Silicon — not even inside a virtual machine, because a VM shares
the host's physical CPU and ARM does not reproduce the same transient-execution
behaviour.

I therefore ran the experiments on an **Intel x86 cloud server** via AWS EC2:

| Item | Value |
|---|---|
| Instance type | `t3.micro` (AWS EC2) |
| CPU | Intel® Xeon® Platinum 8175M @ 2.50 GHz (Skylake-SP, 2017) |
| OS | Ubuntu 24.04 LTS |
| Kernel | `7.0.0-1021-aws` |
| Toolchain | gcc / build-essential, git |

The Xeon 8175M is a Skylake-generation part released **before** Intel added
in-silicon Meltdown fixes, which made it a good candidate for testing both
attacks.

### 2.2 Disabling the OS mitigations

By default the Linux kernel ships with Meltdown/Spectre mitigations enabled
(KPTI, retpolines, etc.). To expose the vulnerabilities I edited the GRUB
boot configuration and added the kernel boot flags `mitigations=off nopti`,
then regenerated GRUB and rebooted. On the AWS Ubuntu image the relevant file
is `/etc/default/grub.d/50-cloudimg-settings.cfg` (not the usual
`/etc/default/grub`).

After rebooting, `/proc/cmdline` confirmed the flags were active, and the
kernel's own vulnerability interface
(`/sys/devices/system/cpu/vulnerabilities/*`) reported:

```
meltdown     : Vulnerable
spectre_v1   : Vulnerable: __user pointer sanitization and usercopy barriers only; no swapgs barriers
spectre_v2   : Vulnerable; STIBP: disabled; PBRSB-eIBRS: Not affected; BHI: Vulnerable
```

The `spectre-meltdown-checker` script agreed, marking the three core CVEs as
**KO** (vulnerable):

```
CVE-2017-5753 (Spectre v1)  : KO
CVE-2017-5715 (Spectre v2)  : KO
CVE-2017-5754 (Meltdown)    : KO
```

### 2.3 Problems encountered and how I fixed them

1. **Wrong architecture (M5 Mac).** The PoCs are x86-only and would not run on
   my ARM laptop. *Fix:* provisioned an Intel `t3.micro` EC2 instance and ran
   everything there over SSH.
2. **Accidentally selected a SQL Server AMI.** The first launch failed with
   *"Microsoft SQL Server is not supported for the instance type t3.micro."*
   *Fix:* re-launched with the plain **Ubuntu Server 24.04 LTS** image.
3. **SSH connection timed out.** The launch wizard's "My IP" rule had saved an
   **IPv6** source address, while my Mac was connecting over IPv4. *Fix:*
   edited the security group's inbound rules, deleted the stale rule, and added
   an SSH (port 22) rule with source `0.0.0.0/0` (Anywhere-IPv4). Also deleted
   the leftover MSSQL (port 1433) rule.
4. **`lscpu: command not found` / `sudo: a password is required`.** These
   appeared because a failed SSH left me typing Linux commands into my **Mac's**
   shell instead of the server. *Fix:* waited for the real `ubuntu@ip-...`
   prompt before running any Linux commands.
5. **Reconnected too early after reboot.** The post-reboot commands ran on the
   Mac again. *Fix:* waited ~1 minute for the instance to finish booting, then
   re-SSH'd.

### 2.4 Did it work?

- **Spectre v1 — YES**, fully. The attack recovered the entire secret string.
- **Meltdown — NO (test), PARTIAL (kaslr).** The standard `./test` leak hung
  and recovered nothing; the `./kaslr` tool leaked a kernel address but could
  not converge on a stable value. See §4 for the explanation.

---

## 3. Results

*(Screenshots are in the `screenshots/` folder.)*

### 3.1 Environment confirmation
- `01-cpu-kernel.png` — Intel Xeon Platinum 8175M, kernel 7.0.0-1021-aws
- `02-vulnerabilities.png` — `/proc/cmdline` shows `mitigations=off nopti`; kernel reports Meltdown/Spectre **Vulnerable**
- `03-checker-summary.png` — `spectre-meltdown-checker` SUMMARY: CVE-2017-5753 / -5715 / -5754 all **KO**

### 3.2 Spectre v1 — SUCCESS
`04-spectre-success.png`. The PoC built with
`INTEL_MITIGATION_DISABLED LINUX_KERNEL_MITIGATION_DISABLED` and read all 40
secret bytes. Reading the recovered characters in order spells the known test
secret:

> **"The Magic Words are Squeamish Ossifrage."**

Each byte is reported either as `Success` (the correct value won cleanly,
score = 2) or `Unclear` (the correct value still scored highest at ~997–999,
but cache noise value `0x02` also scored high). In every case the top-ranked
guess was the correct character, so the full secret was recovered.

### 3.3 Meltdown — did not leak
- `05-meltdown-test.png` — `./test` printed `Expect: (insert random quote here)` and `Got: (` then stalled; no secret was recovered (interrupted with Ctrl-C).
- `06-meltdown-kaslr.png` — `./kaslr` leaked a kernel direct-physical-map offset (`0xffff88...`) but the value kept changing and never stabilised.

---

## 4. Discussion: why the results differ, and how to fix the attacks

### 4.1 Why Spectre worked but Meltdown did not

Although the Xeon 8175M's silicon predates Intel's Meltdown fix, the attack
still has to defeat two additional layers that AWS controls: the **CPU
microcode** (which AWS keeps updated) and the **KVM hypervisor** the instance
runs under. These block the direct kernel-memory read that `./test` relies on,
so Meltdown produced no clean leak. The `./kaslr` tool got slightly further —
leaking a kernel map offset through the same mechanism — but could not lock
onto a reliable value in the noisy, shared cloud environment.

Spectre v1, by contrast, never crosses the user/kernel boundary: it only makes
the process leak data it already owns, through branch misprediction. The
hypervisor and KPTI cannot stop that, which is exactly why Spectre is
considered far harder to eliminate. This split result mirrors the original
2018 findings — Meltdown was closed quickly, Spectre lingers.

### 4.2 Fixes

**Software:**
- **KPTI (Kernel Page-Table Isolation)** — removes kernel mappings from the
  user-space page tables, so kernel memory is simply not present to be leaked.
  This is the primary Meltdown defence (the `nopti` flag disables it).
- **Retpolines** and **IBRS/IBPB/STIBP** microcode-assisted barriers — prevent
  the branch-target poisoning used by Spectre v2.
- **`lfence` speculation barriers** and **array-index masking** — stop the
  out-of-bounds speculative load in Spectre v1.
- Application-level hardening, e.g. browsers reducing timer precision to make
  Flush+Reload timing harder.

**Hardware:**
- **CPU microcode updates** that add the control bits the above mitigations
  depend on.
- **Redesigned cores** (Intel Whiskey Lake and later) that resolve the
  permission check *before* forwarding speculative data, closing Meltdown in
  silicon, plus **enhanced IBRS (eIBRS)**.
- Longer-term research into **cache partitioning / isolation** so that
  speculative execution leaves no shared-cache footprint to measure.

---

## 5. Repositories used

- Spectre PoC: `https://github.com/crozone/SpectrePoC`
- Meltdown PoC: `https://github.com/IAIK/meltdown`
- Vulnerability checker: `https://github.com/speed47/spectre-meltdown-checker`
