# Meltdown and Spectre — Proof-of-Concept Experiment

**Author:** Joel Joshua Thomas
**UH ID:** 2489116 &nbsp;|&nbsp; **Email:** jthoma62@CougarNet.UH.EDU
**Repository:** https://github.com/JoelJoshuaThomas/COSC6385_Meltdown_Spectre
**Platform used:** AWS EC2 `t3.micro` (free tier), Intel Xeon Platinum 8259CL (Cascade Lake), Ubuntu 26.04 LTS, kernel `7.0.0-1018-aws`, running as a VM guest.
**Demo code:** [IAIK/meltdown](https://github.com/IAIK/meltdown), [flxwu/spectre-attack-demo](https://github.com/flxwu/spectre-attack-demo), [speed47/spectre-meltdown-checker](https://github.com/speed47/spectre-meltdown-checker).

Terminal screenshots from the run are in the [`screenshots/`](screenshots/) folder.

---

## 1. How the attacks work

Both Meltdown and Spectre are **transient-execution** attacks: they abuse the fact that modern CPUs execute instructions *speculatively* / out-of-order for performance, and that the micro-architectural side effects of those speculative instructions (specifically, which cache lines they load) are **not** rolled back when the speculation is squashed. The attacker then recovers the secret through a **cache timing side channel** (Flush+Reload): memory that was speculatively touched is read back faster, revealing its value one byte at a time.

### Meltdown (CVE-2017-5754, "rogue data cache load")
Meltdown exploits **out-of-order execution**. An instruction that reads a privileged (kernel) address raises a fault, but on affected CPUs the dependent instructions after it still execute *transiently* before the fault is delivered — long enough to encode the fetched byte into the cache. The attacker suppresses the fault (via a signal handler or Intel TSX) and reads the byte back through Flush+Reload. The result: a user process reads kernel memory, breaking the user/kernel isolation boundary.

### Spectre (CVE-2017-5753 V1 / CVE-2017-5715 V2)
Spectre exploits **speculative execution via the branch predictor**. The attacker *mistrains* a branch (Variant 1: a bounds check; Variant 2: an indirect branch target) so the CPU speculatively runs a "gadget" that accesses out-of-bounds or cross-context data and leaks it through the cache channel. Unlike Meltdown, Spectre makes the victim leak its *own* accessible data, so it does not depend on the kernel isolation flaw.

---

## 2. Experiment setup and experiences

My own machine is an **Apple-Silicon (M-series) Mac**, which is **ARM**, so it cannot build or run the x86-only PoC code (`clflush`, `rdtscp`, etc.). I therefore used a **Linux VM on AWS EC2** — a `t3.micro` running Ubuntu 26.04 — which the assignment explicitly suggests ("try to use a Linux virtual machine"). A cloud VM also lets me control the kernel command line, so I could test both with mitigations on and off.

**Procedure (run over SSH on the instance):**
```bash
# Toolchain
sudo apt-get update -y && sudo apt-get install -y build-essential git

# 1. Vulnerability scan (baseline, mitigations ON)
git clone https://github.com/speed47/spectre-meltdown-checker.git
sudo ./spectre-meltdown-checker/spectre-meltdown-checker.sh --explain

# 2. Spectre PoC
git clone https://github.com/flxwu/spectre-attack-demo.git
cd spectre-attack-demo && gcc -std=c99 -O0 spectre.c -o spectre && ./spectre

# 3. Meltdown PoC
git clone https://github.com/IAIK/meltdown.git
cd meltdown && make && taskset 0x1 sudo ./test

# 4. Disable CPU mitigations and re-scan (kernel command line)
echo 'GRUB_CMDLINE_LINUX="mitigations=off"' | sudo tee /etc/default/grub.d/99-mitigations.cfg
sudo update-grub && sudo reboot
# after reboot:
cat /proc/cmdline                 # confirm mitigations=off
sudo ./spectre-meltdown-checker/spectre-meltdown-checker.sh
```

### Problems encountered and how they were fixed
1. **Local machine can't run the PoCs.** The Mac is ARM; the demos are x86. **Fix:** ran everything on an x86 Linux EC2 VM.
2. **SSH "Operation timed out."** The launch-wizard security group had an SSH inbound rule scoped to an **IPv6** range only (`2600:1700::/32`), but my client connected over IPv4, so the firewall dropped it. **Fix:** added an inbound SSH rule for IPv4 (`0.0.0.0/0` for the short-lived box).
3. **`mitigations=off` didn't take effect the first time.** `/proc/cmdline` still showed the stock flags. The AWS Ubuntu cloud image re-sets `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub.d/50-cloudimg-settings.cfg`, which runs *after* `/etc/default/grub` and overrode my edit. **Fix:** added `mitigations=off` via `GRUB_CMDLINE_LINUX` in a later file, `/etc/default/grub.d/99-mitigations.cfg`, then re-ran `update-grub` and rebooted — `/proc/cmdline` then showed `mitigations=off`.

### Does it work in the end?
- **Spectre: yes** — the PoC leaked the secret, and the checker flips Spectre V1/V2 to *vulnerable* once mitigations are off.
- **Meltdown: no kernel leak on this hardware** — the basic own-address-space primitive runs, but the CPU (Cascade Lake) is hardware-fixed, so the checker reports Meltdown *not vulnerable* even with mitigations disabled.

---

## 3. Results

### CPU / environment
Intel Xeon Platinum 8259CL (Family 0x6, Model 0x55, Stepping 0x7), microcode 0x5003901, codename Skylake-X / **Cascade Lake**, running as a VM guest.
*(screenshot: `spectre-meltdown-checker` Hardware check)*

### Spectre PoC — **successful leak**
The demo recovered the hidden strings byte-by-byte through the cache side channel:
```
This is some sample sensitive data
This is some other sample sensitive data
```
*(screenshot: `./spectre` output)*
Note: many rows are labelled "Unclear" rather than "Success" — this is only the demo's strict confidence threshold (the noise byte `0x02` also scored high); the recovered characters are nonetheless correct, so the leak succeeded. Spectre leaked **even with the default kernel mitigations active**, because the PoC attacks its own process and is not compiled with Spectre mitigations.

### Meltdown PoC
`make` built all demos; `./test` (Demo #1) read its target string from its **own address space** — confirming the transient-read + Flush+Reload primitive works, but, per the IAIK README, this demo does **not** break any isolation. The kernel-boundary Meltdown is **not reproducible** here (see checker below).
*(screenshot: `./test` output showing Expect == Got)*

### KASLR-break attempt
The IAIK `kaslr` demo — which uses the Meltdown primitive to defeat Kernel Address Space Layout Randomization by scanning the kernel direct-map for the kernel base — was also run (`sudo taskset 0x1 ./kaslr`). On a vulnerable CPU this finds the base in seconds; here it ran for **over 10 minutes without converging**, cycling through candidate addresses (e.g. `0xffff88a100000000`) and never confirming the base, until it was interrupted. Same conclusion as above: the in-silicon fix (`RDCL_NO`) + KPTI that block the cross-privilege read also deny `kaslr` the leak it needs, so **KASLR could not be broken** on this hardware.

*(screenshot: `kaslr` spinner probing the direct-map region, interrupted after >10 min)*

### Checker summary — mitigations ON vs OFF

| CVE | Mitigations **ON** | Mitigations **OFF** |
|---|---|---|
| CVE-2017-5753 (Spectre V1) | NOT VULNERABLE | **VULNERABLE** |
| CVE-2017-5715 (Spectre V2) | NOT VULNERABLE | **VULNERABLE** |
| CVE-2017-5754 (Meltdown)   | NOT VULNERABLE | NOT VULNERABLE |

*(screenshots: both checker SUMMARY lines, and `cat /proc/cmdline` showing `mitigations=off`)*

The contrast is the key finding: disabling the OS mitigations re-exposes Spectre V1/V2 (they are mitigated in *software* — swapgs/usercopy barriers for V1, retpolines for V2), whereas Meltdown stays closed because this CPU carries the **in-silicon** fix, so no software toggle re-opens it.

---

## 4. How the attacks are fixed (software and hardware)

**Meltdown**
- *Software:* **KPTI / PTI** (Kernel Page-Table Isolation, originally KAISER) — the kernel's pages are unmapped from the user address space, so a transient read can't reach them. This was the emergency 2018 fix; it carries a context-switch performance cost (reduced by `INVPCID`).
- *Hardware:* newer Intel CPUs (Whiskey Lake / Cascade Lake onward) fix Meltdown **in silicon** and advertise it via the `RDCL_NO` capability bit; those CPUs don't need PTI. The 8259CL used here is in that fixed generation, which is why Meltdown could not be reproduced.

**Spectre**
- *Variant 1 (software):* bounds-clipping / `__user` pointer sanitization and `usercopy`/`swapgs` barriers (e.g. `array_index_nospec`) inserted at vulnerable sites.
- *Variant 2 (software + microcode):* **retpolines** (replace indirect branches with a return trampoline the predictor can't steer), plus CPU/microcode controls **IBRS / IBPB / STIBP**, and **RSB filling**.
- *Application level:* browser **site isolation** and reduced-precision timers to blunt JavaScript-based Spectre.
- Spectre has no single clean hardware fix the way Meltdown does; it is addressed through a combination of microcode, compiler, OS, and application mitigations, which is why it remains the more persistent of the two families.

---

## 5. Conclusion
Spectre was reproduced successfully and shown to depend on OS-level software mitigations (vulnerable once `mitigations=off`). Meltdown could not be reproduced as a cross-privilege leak because the test CPU is a hardware-fixed Cascade Lake part; only the basic own-address-space primitive ran. This matches the broader picture: Meltdown was closed by KPTI and then by silicon (`RDCL_NO`), while Spectre persists and relies on layered software/microcode defenses.

## References
- Lipp et al., *Meltdown: Reading Kernel Memory from User Space*, USENIX Security 2018.
- Kocher et al., *Spectre Attacks: Exploiting Speculative Execution*, IEEE S&P 2019.
- https://github.com/IAIK/meltdown · https://github.com/flxwu/spectre-attack-demo · https://github.com/speed47/spectre-meltdown-checker
