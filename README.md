# GameSir Nova Lite on Fedora 45 — Archive Notes

- **Date:** 2026-12-27
- **System:** Fedora Linux 45 (Workstation Edition), kernel `7.3.11-300.fc45.x86_64`
- **Hardware:** GameSir Nova Lite (original) — 2.4GHz USB dongle & USB-C wired

---

## Problem

On connect/wake, both the 2.4GHz dongle and USB-C cable briefly attempted Xbox 360 mode and immediately fell back to generic HID (lemon-green Home LED, no `xpad`, no rumble):

```text
3537:2106  Zikway HID zk        (idle dongle)
045e:028e  bcdDevice=1.10       -> unable to read config index 0 descriptor/start: -19
3537:1041  Zikway HID gamepad   (fallback, usbhid / hid-generic)
```

Port swaps (`05:00.3`, `07:00.3`, `07:00.4`) and `View + Menu` mode switching over the dongle did not fix it. The same dongle worked as Xbox green on Windows.

## Root Cause & Fix

Linux enumerated the brief `045e:028e` mode-switch device too quickly for the dongle/controller MCU. Adding `USB_QUIRK_DELAY_INIT` (`g`) for `045e:028e` gives it time to finish negotiating XInput and come up as **`3537:1040` (`2.4G XBOX 360 For Windows`)** with **`Driver=xpad`** and full force feedback.

A/B test summary (11/11 consistent):

- `""` (none), `045e:028e:n`, `045e:028e:k` → `3537:1041` (`Zikway HID gamepad`)
- `045e:028e:g`, `045e:028e:ngk` → `3537:1040` (`GameSir Nova Lite`, `xpad`)

### Apply Fix (Persists Across Kernel Updates)

`usbcore` is built into the Fedora kernel, so set the quirk via kernel cmdline (`grubby`):

```bash
sudo grubby --update-kernel=ALL --args="usbcore.quirks=045e:028e:g"
```

Apply immediately without rebooting:

```bash
echo "045e:028e:g" | sudo tee /sys/module/usbcore/parameters/quirks
```

### Rollback

```bash
sudo grubby --update-kernel=ALL --remove-args="usbcore.quirks=045e:028e:g"
```

---

## Verification Commands

```bash
# Confirm kernel parameter is active and persisted
cat /proc/cmdline
cat /sys/module/usbcore/parameters/quirks

# Confirm Xbox/XInput mode (3537:1040, NOT 3537:1041) and xpad binding
lsusb | grep -iE '3537|045e'
lsusb -t | grep -B1 -A4 'Class=Vendor Specific Class'
```

Expected after reboot (verified on both 2.4GHz dongle and USB-C):

- `ID 3537:1040 2.4G XBOX 360 For Windows`
- Interface 0: `Class=Vendor Specific Class, Driver=xpad`
- Force feedback capability: `ff=107030000 0`

### Measure Real Polling Rate (Bypasses Browser Caps)

Swirl the left stick continuously for 5 seconds:

```bash
uv run python -c "import glob,os,select,struct,time; dev=next('/dev/input/'+os.path.basename(os.path.dirname(os.path.dirname(p))) for p in glob.glob('/sys/class/input/event*/device/name') if open(p).read().strip()=='GameSir Nova Lite'); print('Reading',dev,'— swirl a stick for 5s...'); sz=struct.calcsize('llHHI'); ts=[]; end=time.monotonic()+5; f=open(dev,'rb'); [ts.append(s+u*1e-6) for _ in iter(lambda: time.monotonic()<end and bool(select.select([f],[],[],max(0,end-time.monotonic()))[0]), False) for s,u,t,c,v in [struct.unpack('llHHI', f.read(sz))] if t==0 and c==0]; f.close(); d=sorted(b-a for a,b in zip(ts,ts[1:]) if b>a); print(f'Packets: {len(ts)} | Avg: {len(d)/sum(d):.1f} Hz ({sum(d)/len(d)*1000:.2f} ms) | Median: {1/d[len(d)//2]:.1f} Hz ({d[len(d)//2]*1000:.2f} ms) | Min: {d[0]*1000:.2f} ms' if d else 'No motion captured')"
```

---

## Polling Rate Notes

- **2.4GHz dongle (original Nova Lite):** USB descriptor advertises `bInterval = 1` (1 ms / 1000 Hz), but the controller firmware itself sends reports at **\~125 Hz (8 ms)**. Measured: `Avg: 100.7 Hz (9.93 ms) | Median: 125.1 Hz (8.00 ms) | Min: 2.63 ms`.
- **USB-C wired (XInput mode):** Original Nova Lite reaches up to \~940–1000 Hz wired. *(1000 Hz over both wired and 2.4GHz is on the newer Nova 2 Lite.)*
- **Firefox / browsers:** The W3C Gamepad API will not show 1000 Hz because testers are capped by `requestAnimationFrame` (monitor refresh rate) or clamped `setInterval` timers (4 ms / 250 Hz). Always measure real Hz via `evdev`.

---

## Gotchas

- Seeing `045e:028e: unable to read config index 0 descriptor/start: -19` once during reconnect is **normal** — it switches to `3537:1040` right after.
- Fix is **VID:PID-scoped**, so any USB port works.
- **Do NOT** use the *GameSir Connect* desktop app to update the original Nova Lite dongle (can brick it). Use the GameSir mobile app for controller firmware if ever needed.
- If reconnect loops ever occur on `3537:1040`, test `usbcore.quirks=045e:028e:g,3537:1040:g` or `045e:028e:ngk`.&#10;

