# Hyprland + PipeWire Audio Fix

Fixes, on a fresh Arch + Hyprland install:

- **No sound at all** out of the box
- **HDMI/monitor "speakers"** being picked as the default output even
  though the monitor has no speakers
- **Laptop speakers silent** even when correctly selected as default
  and at 100% volume in `wpctl`/`pavucontrol`
- **Bluetooth speaker** not being preferred automatically when connected
  (and not falling back to laptop speakers cleanly when it disconnects)

If you're re-running this after a fresh Arch install, skip straight to
**[Quick fix](#quick-fix)**. The **[Diagnostic story](#diagnostic-story)**
section below explains *why* each step exists, in case any part of your
situation differs (different hardware, different symptom).

## Quick fix

1. **Install required packages** (a minimal Arch install often skips these):
   ```bash
   sudo pacman -S alsa-utils
   ```
   `wpctl` (PipeWire) and `pipewire`/`pipewire-pulse`/`wireplumber` are
   assumed already installed and running, since they're standard on most
   Hyprland setups. Confirm with:
   ```bash
   systemctl --user status pipewire pipewire-pulse wireplumber
   ```

2. **Drop in the two WirePlumber config files from this repo:**
   ```bash
   mkdir -p ~/.config/wireplumber/wireplumber.conf.d
   cp wireplumber.conf.d/51-disable-hdmi-audio.conf ~/.config/wireplumber/wireplumber.conf.d/
   cp wireplumber.conf.d/52-bluetooth-priority.conf ~/.config/wireplumber/wireplumber.conf.d/
   systemctl --user restart wireplumber pipewire pipewire-pulse
   ```
   This permanently disables HDMI/DisplayPort audio sinks and makes
   Bluetooth outrank the laptop speaker when connected (falling back to
   the laptop speaker automatically when Bluetooth disconnects).

3. **Check for the ALSA hardware mute** (this was the actual root cause
   of "laptop speaker silent" on this hardware - PipeWire/wpctl can show
   100% volume and "unmuted" while the speaker is muted one layer below,
   at the codec/ALSA level, where wpctl can't see it):
   ```bash
   amixer -c 0 scontents | grep -A3 "'Speaker'\|'Headphone'"
   ```
   If either shows `[off]` at the end of the `Front Left`/`Front Right`
   lines, unmute them:
   ```bash
   amixer -c 0 set Headphone unmute
   amixer -c 0 set Speaker unmute
   amixer -c 0 set Speaker 100%
   ```

4. **Make the ALSA fix permanent:**
   ```bash
   sudo alsactl store
   ```
   This writes the current mixer state to `/var/lib/alsa/asound.state`,
   which `alsa-restore.service` reads back automatically on every boot
   (it's a static oneshot service - no need to `enable` it, it's already
   wired into boot/shutdown).

5. **Test:**
   ```bash
   pw-play /usr/share/sounds/gnome/default/alarms/mystery.oga
   ```
   (any `.oga`/`.wav` under `/usr/share/sounds` works - `find /usr/share/sounds -iname "*.oga" | head -5`
   if that exact file isn't present on your system)

That's it - steps 1-4 are the complete, permanent fix.

## Diagnostic story

Worth reading if step 3's `amixer` check doesn't find a muted control
on your hardware, or if symptoms differ - this walks through how each
problem was actually isolated, layer by layer, so you can apply the
same process to a different root cause.

### Layer 1: is the audio stack even running?

```bash
systemctl --user status pipewire pipewire-pulse wireplumber
```
All three should be `active (running)`. The `RTKit` warnings in the
logs (`RTKit error: org.freedesktop.DBus.Error.ServiceUnknown`) are
cosmetic - PipeWire wants realtime scheduling priority for lower
latency, doesn't get it, falls back gracefully. Not the bug.

### Layer 2: what does PipeWire see?

```bash
wpctl status
```
Shows every audio device, sink (output), and source (input) PipeWire
knows about, with `*` marking the current default. This is the single
most useful command in the whole process - start every audio issue here.

**Symptom found:** the HDMI/DisplayPort outputs were showing up as
sinks and sometimes getting auto-selected as default, despite the
monitor having no speakers. `pactl list sinks short` confirmed three
HDMI sinks (`HDMI1`/`HDMI2`/`HDMI3`) alongside the real `Headphones` sink.

**Fix:** WirePlumber's `monitor.alsa.rules` lets you match nodes by
name pattern and disable them outright (`node.disabled = true`), so
they can never be selected, manually or automatically. See
`51-disable-hdmi-audio.conf`. Config lives in
`~/.config/wireplumber/wireplumber.conf.d/` (user overrides) - the
shipped defaults under `/usr/share/wireplumber/` are read-only
reference, never edit those directly.

### Layer 3: is the default sink actually changing when you ask it to?

```bash
wpctl set-default <sink-id>
wpctl status   # check the * actually moved
```
At one point `wpctl set-default` appeared to silently do nothing - the
`*` stayed on the Bluetooth sink. Root cause turned out to be that the
Bluetooth device itself had crashed moments earlier
(`journalctl --user -u wireplumber` showed `pw.node: ... running -> error
(Received error event)` and `spa.bluez5: Failure in Bluetooth audio
transport`), leaving stale/dangling stream state. A clean
`systemctl --user restart wireplumber pipewire pipewire-pulse` resolved it.

If `wpctl status` after a `set-default` doesn't show the `*` where you
expect, check `journalctl --user -u wireplumber -n 50` for crashes
around that timestamp before assuming `wpctl` itself is broken.

### Layer 4: does the sink work via direct test, bypassing default-routing entirely?

```bash
pw-play --target=<sink-id> /usr/share/sounds/gnome/default/alarms/mystery.oga
```
If this fails with `error: no target node available` even when the
sink is listed in `wpctl status`, the sink object may be stale -
restart the three services and retry before going further.

### Layer 5: the actual root cause - hardware/ALSA-level mute

This is the layer `wpctl`/PipeWire **cannot see at all.** Even with the
correct sink selected, 100% volume, and "unmuted" by every PipeWire-side
indicator, the speaker was still silent. The giveaway was finally found
one level down, in raw ALSA:

```bash
amixer -c 0 scontents
```

```
Simple mixer control 'Headphone',0
  Front Left: Playback 87 [100%] [0.00dB] [off]   <- muted here, invisible to wpctl
Simple mixer control 'Speaker',0
  Front Left: Playback 56 [64%] [-23.25dB] [off]   <- also muted, and quiet
```

`amixer` isn't installed by default on a minimal Arch install - it's
part of `alsa-utils` (`sudo pacman -S alsa-utils`), separate from
`pipewire`/`wireplumber`/`pipewire-pulse`.

Also relevant: `'Auto-Mute Mode' Item0: 'Enabled'` - this control
auto-mutes the speaker when the system thinks headphones got plugged
in, and can get stuck in the wrong state. Worth checking first if sound
silently stops working again after previously being fine.

### Layer 6: volume too quiet (separate, smaller issue)

After unmuting, sound worked but was quiet. The `Speaker` ALSA control
was sitting at `64% / -23.25dB` even though `Master`/`Headphone` were
at 100%/0dB - `amixer -c 0 set Speaker 100%` fixed it. For Bluetooth
volume specifically, that's a separate path entirely (doesn't go
through ALSA controls at all) - control it via
`wpctl set-volume <bt-sink-id> 100%`, or higher (e.g. `1.5` for 150%
software-boosted gain) if the speaker's own hardware output is weak.

## Files in this repo

| File | Purpose |
|---|---|
| `wireplumber.conf.d/51-disable-hdmi-audio.conf` | Disables all HDMI/DisplayPort ALSA audio sinks permanently |
| `wireplumber.conf.d/52-bluetooth-priority.conf` | Bluetooth outranks laptop speaker when connected; falls back automatically when disconnected |

## Known non-permanent issue

The Bluetooth speaker has occasionally crashed mid-session at the
transport level (`spa.bluez5: Failure in Bluetooth audio transport` in
`journalctl --user -u wireplumber`) - this looks like a lower-level
Bluetooth stack/firmware instability, not something fixable from
WirePlumber config. The priority rule above means that when it does
crash, audio falls back to the laptop speaker automatically instead of
going silent, which covers the practical symptom even though the
underlying Bluetooth flakiness itself isn't resolved.

If this becomes a frequent annoyance, next steps to investigate (not
yet done): `dmesg | grep -i blue` at the time of a crash for
kernel-level Bluetooth driver errors, and trying alternate codec
settings (e.g. forcing plain SBC instead of a higher-bitrate codec) in
`monitor.bluez.rules` via `bluez5.codecs`.
