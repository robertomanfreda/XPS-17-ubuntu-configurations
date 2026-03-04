# 📝 XPS 17 9720 Touchpad Lag Fix on Ubuntu 24.04 LTS

## Problem

On **Dell XPS 17 9720** running Ubuntu 24.04 LTS with Wayland, users may experience:

- Touchpad lag or micro-freezes  
- Choppy scrolling  
- Perceived input delay, especially with 3- or 4-finger gestures  

The touchpad hardware is fine; the issue originates from **the Intel graphics pipeline**.

---

## Cause

- The internal display is wired to the **Intel Iris Xe integrated GPU**  
- The Linux driver `i915` manages the panel  
- On some combinations of **Wayland + GNOME + kernel 5.x/6.x**, **Panel Self Refresh (PSR)** causes micro-stutters  

**PSR** is an energy-saving feature: when the screen is static, the GPU stops redrawing frames. This introduces a small delay in refresh during input and gestures.

---

## Solution

Disable PSR via a kernel parameter.

### Steps

1. Open the GRUB configuration:

```bash
sudo nano /etc/default/grub
```

2. Modify the line:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```

to:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i915.enable_psr=0"
```

3. Save and update GRUB:

```bash
sudo update-grub
```

4. Reboot the system

---

## Verification

After reboot, check:

```bash
cat /sys/module/i915/parameters/enable_psr
```

It should return:

```text
0
```

If so, PSR is disabled and the touchpad should now be **smooth and responsive**.

---

## Result

- Touchpad and gestures are fluid  
- Scrolling without micro-freezes  
- GNOME performance noticeably improved  
- Slightly higher battery consumption (minimal on XPS 17)  
