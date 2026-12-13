# JetDroid GT-S8000 "Samsung Experience" Upgrade

Improved CyanogenMod 7.1 (Android 2.3.7) build for the Samsung Jet GT-S8000,
based on the CM7.1 ROM by Carlos_Manuel / KB-JetDroid / Dopi.

## Galaxy Ace (GT-S5830) TouchWiz import

Everything usable from the official S5830BUKS2 firmware (Android 2.3.5,
TouchWiz 3.0) has been imported:

- **Genuine TouchWiz framework skin** — 691 framework drawables ported from
  the Ace's framework-res.apk (status icons, buttons, dialogs, lists,
  progress bars, spinners, checkboxes...), upscaled mdpi→hdpi (1.5x,
  alpha-aware bilinear). All 224 compiled 9-patches were re-serialized with
  their `npTc` chunk data (stretch/padding tables) scaled correctly.
- **Real TouchWiz battery icons** in the status bar (replacing the drawn
  approximations from the first pass), plus the full TW status icon set.
- **TouchWiz Home launcher** (`TouchWiz30Launcher.apk`, package
  `com.sec.android.app.twlauncher`): Samsung shipped it without its code
  (`.odex` only), so it was **deodexed** with baksmali against the Ace's own
  framework odexes, reassembled to a Gingerbread dex, and re-signed with the
  AOSP testkey. It declares `android.uid.shared`, which the CM7 ROM's
  existing shared-uid apps reject (different build key), so the manifest's
  uid string was binary-patched to a unique name — the launcher runs under
  its own uid and **installs and runs cleanly** (verified live over adb:
  process stable, no force-closes). ADW Launcher remains installed as
  fallback. *To make it the default home: press Home → choose TouchWiz →
  "Use by default".*
- **Samsung sound set** — 60 genuine files: ringtones (Classic Bell etc.),
  notifications (Cloud, Sherbet...), alarms, and the TW UI sounds
  (Effect_Tick, TW_Waterdrop, Lock/Unlock, camera clicks, LowBattery,
  Charger_Connection...). Defaults set to the Ace's own:
  ringtone `Classic_bell.ogg`, notification `01_Cloud.ogg`,
  alarm `Alarm_Buzzer.ogg`. Enable "Audible selection/touch sounds" in
  Settings → Sound to hear the TW effects.
- **Wallpaper** — the Ace's iconic default "Zanzibar" (center-cropped to
  480x800) is the system default; all Ace wallpapers plus a clean
  Samsung-blue gradient are in `Wallpapers/` on the FAT partition
  (visible in Gallery → set as wallpaper).

Not portable (and why): the Ace's boot animation is Samsung's proprietary
`QMG` format (only decodable by Samsung's boot binary — the generated
Galaxy-S-style `bootanimation.zip` is used instead); the Ace's SystemUI
app and lockscreen need Samsung framework internals that CM7 doesn't have;
`TwWallpaperChooser` has no runnable code inside (odex-only).

## What was improved (first pass)

### 1. Real battery percentage + charging support
The stock ROM shipped with the **fake battery driver** — it always reported a
fixed level (why the phone always showed 70%). This build replaces it:

- New kernel **3.0.31+** (JetKernel_3.0, Dopi's tree) built with the real
  **ADC battery driver** (`spica_battery`, from tom3q's Spica kernel).
- **The Jet's real battery GPIOs are wired up now.** The 3.0 board file had
  inherited Spica pin assignments that were wrong for the Jet; verified
  against Dopi's original 2.6.35 `jet_gpio.h` **and** live testing:
  - `GPK0`  = CHG_EN (charger enable, active high, left in stock state)
  - `GPL11` = TA_CONNECTED_N (charger/TA detect, active low, EINT19)
  - `GPM2`  = **WLAN OOB host-wake (EINT25)** — the bcmdhd driver requires
    this interrupt to open the device; charging status is therefore derived
    from the TA line + gauge (no CHG_ING line on this board)
- **ADC channel auto-detect at boot:** the battery voltage channel was never
  verified for the Jet (even the 2.6.35 Jet kernel used the fake battery
  driver). The driver now scans all 8 ADC channels at probe, logs every
  reading to dmesg and picks a plausible gauge channel. If nothing looks
  like a battery it runs in **safe mode**: the level is pinned to 50% so the
  phone stays fully usable, while charging status still comes from the real
  hardware lines.
- Full diagnostics via `cat /sys/class/power_supply/battery/batt_jetdiag`
  (all ADC channels, plug/charge GPIO states). The ROM writes a report to
  `/data/local/jetbattery.txt` (and `/sdcard` if mounted) on every boot via
  `/system/etc/init.d/08batterydiag`.

**Calibrated (final):** the gauge is **ADC channel 1** through a ~3:1 voltage
divider (counts = V × 413.6), verified live against charging behaviour:
post-charge surface voltage read ~1709 counts (≈ full), the discharge since
tracks the real Li-ion curve. The capacity table is baked into
`mach-gt_s8000.c` (`jet_battery_percent_lut`); runtime toggles remain via
`batt_calibrated` (echo 0 to re-enable the safety floor) and the raw state is
always visible in `batt_jetdiag`.

**If the percentage looks wrong** on your battery: let the phone run for a
few minutes, then look at `/sdcard/jetbattery.txt` (written automatically on
boot by `/system/etc/init.d/08batterydiag`). It contains the raw ADC value
(`batt_vol_adc`), the voltage and the percent. The driver can be calibrated
at runtime without reflashing:

    echo <adc-calibration-value> > /sys/class/power_supply/battery/batt_vol_adc_cal

Report the values from `jetbattery.txt` and the calibration can be baked into
the next build.

### 2. Better GPU support
- The ROM already shipped Samsung's **FIMG-3DSE** OpenGL ES stack
  (`libGLES_fimg.so` — the open-source OpenFIMG driver) — but the shipped
  kernel had the GPU drivers compiled in with stale duplicate modules lying
  around. This build ships **freshly built matching modules**
  (`s3c_g2d.ko`, `s3c_g3d.ko`) that load cleanly at boot.
- `debug.sf.hw=1` added to `build.prop`: SurfaceFlinger now uses the GPU for
  screen composition instead of the CPU (smoother scrolling/animations).
- `ro.opengles.version=65537` (GLES 1.1 hardware) — verified.
- **CheckJNI disabled** — the old `build.prop` had `ro.kernel.android.checkjni=1`
  overriding the `=0` line, which made the JIT much slower than necessary.
  This alone is a noticeable speed-up.
- Ondemand governor tuned (200 ms sampling, 85% up-threshold) and SD-card
  read-ahead raised to 512 KB — the whole ROM runs from the card, so this
  helps everything.
- Stale 2.6.35 modules (`ak8973.ko`, `akm8975.ko`, `kr3dm.ko`) that could
  never load removed.
- Rebuilt `bcmdhd.ko` (Wi-Fi) matching the new kernel.

### 3. Samsung TouchWiz-style UI
- **TouchWiz-style battery icons** in the status bar: white rounded battery
  with green fill (red below 15%), plus a lightning-bolt charging animation —
  drawn from scratch in the original 22x38 hdpi format.
- **Near-black statusbar background** (26x38 9-patch) — TouchWiz 3.0 look.
- **Deep-blue Samsung-style default wallpaper** (480x800, generated).
- Samsung stock ringtones were already set as defaults (Playa.ogg etc.).

### 4. Samsung-style boot animation
- New `bootanimation.zip` (480x800@30fps): white screen, "SAMSUNG" wordmark
  fades in, then an endless Galaxy-S-style **blue light sweep** passing
  through the letters.
- New `initlogo.rle` (early static logo) in the same design.
- New `/system/etc/bootlogo.png` (shown by show_logo), 320x480 like the
  original.

### 5. Extras fixed along the way
- `vold.fstab` pointed at the **emulator's** goldfish MMC path, so the FAT
  partition of the card was never automounted in Android. It now points at
  the real SDHCI controller (`s3c-sdhci.0`), so `/mnt/sdcard` works.
- Missing `/sbin/setupenv.sh` (called by init.jet.rc on every boot) created.
- Broken `insmod /lib/modules/...` paths corrected to `/system/lib/modules/`.
- `06mountsd`'s dead ext3 sd-ext logic is harmless (FAT partition is now
  handled by vold).

## Second pass: sound + camera / video recording

### 6. Real Jet audio hardware (MAX9880 codec + MAX8906 amplifier)

Earlier builds drove the audio through the **Galaxy Spica's** ASoC machine
driver (AK4671 codec + MAX9877 amp) on the theory that the Jet had the same
parts. **It doesn't.** The Jet has a **Maxim MAX9880** I2S codec and the
headphone/speaker amplifier lives inside the **MAX8906 PMIC**. The proof is
in the phone itself: the shipped `libaudio.so` asks the kernel for mixer
controls named `SDACA Attenuation`, `LOUTP`, `Microphone Pre-Amp`… which are
MAX9880 registers — no AK4671 driver ever exposes those names, so every
routing call silently did nothing.

This build ports the KB-JetDroid MAX9880 stack into the 3.0 kernel:

- `sound/soc/codecs/max9880.c` (codec) + `max8906-amp.c` (PMIC amp, audio
  registers 0x84-0x8E on the PMIC's GPM page) + the
  `gt_s8000_max9880_max8906.c` ASoC machine driver.
- Board wiring: codec `max9880` at **i2c 0x10** and `max8906-codec` at
  **i2c 0x3c** on the Jet's 1.8 V GPIO i2c bus (`GPO8/GPO9`, bus 5) — the
  names the machine driver binds to (`max9880-codec.5-0010`,
  `max8906-codec.5-003c`).
- Mic bias is switched through the MAX8906 `WMEMEN` regulator when a mic
  path is opened (main mic / ear mic DAPM events).
- The ALSA control names now match what the shipped `libaudio.so` sets
  (`Speaker Switch`, `Headphones Switch`, `Earpiece Switch`, `Main Mic
  Switch`, `Ear Mic Switch`, `Input Mixer`, `Master Playback Volume`,
  `Microphone Pre-Amp`/`PGA`, `LOUT Mixer DACL`, `LIN Mixer LIN3` …), so
  speaker/headphone/mic routing and volumes finally apply.

**Check it:** after boot, `cat /proc/asound/cards` should list `GT-S8000`
and `ls /proc/asound/card0` should show `pcm0c pcm0p control0`. If the card
is missing, `dmesg | grep -iE 'max9880|gt_s8000|asoc'` shows why.

### 7. Camera + video recording

The S3C6410 CAMIF block now has a working driver stack and the userspace
HAL the ROM ships (`libcamera.so`, V4L2 generation) finds everything it
looks for:

- **s3c-fimc** camera host (media-controller version) + **s5k4ca** sensor
  subdev driver, wired on i2c bus 0 at address `0x3c` with the Jet's camera
  GPIOs (`CAM_EN` GPK1, `5M_EN` GPL3, `MCAM_RST_N` GPF3) and the CAMIF pin
  mux. The HAL enumerates the capture node by name — the fimc device is
  registered as `s3c-fimc.0` so the node is named `s3c-fimc.0.capture`,
  exactly what `libcamera.so` opens.
- **s3c-jpeg** hardware JPEG encoder: its two video nodes are now named
  `s3c-jpeg.enc` / `s3c-jpeg.dec` (both used to be called `s3c-jpeg`, which
  the HAL's `s3c-jpeg.enc` lookup could never match). Snapshots go through
  the hardware encoder instead of the slow software path.
- **`media_profiles.xml`** now carries real camcorder profiles (h263 +
  amrnb, 352x288 high / 176x144 low @ 20 fps, 3GP) — before, the file was
  the AOSP stub with no `CamcorderProfiles` at all, so Camcorder mode had
  nothing to record with.
- `ueventd.jet.rc` grants the camera HAL access to `/dev/video*` and
  `/dev/media*` (the fimc-md media-controller node).

**Check it:** `ls /sys/class/video4linux/*/name` should print
`s3c-fimc.0.capture`, `s3c-fimc.0.m2m` (name may vary), `s3c-jpeg.enc`,
`s3c-jpeg.dec`, and `dmesg | grep -E 'fimc|s5k4ca'` should show
`Registered sensor subdevice s5k4ca`. Then open Camera for preview/
snapshots and Camcorder for video recording.

**If the camera stays black:** the sensor didn't answer on i2c. Check
`dmesg | grep -i s5k4ca` — the sensor identity (S5K4CA) and i2c address
`0x3c` come from the JetDroid 2.6-era driver set (`JetKernel_modules`), and
the power-on sequence in `mach-gt_s8000.c` (`jet_s5k4ca_set_power`) is the
place to tune `CAM_EN`/`5M_EN`/reset timing for your board revision.

Not wired up (yet): the front VGA camera (a `s5k6aa` driver is in the tree
but its module/power wiring is unverified), and the voice-call mic path
mixer switches (`GSM Send`, `Sub Mic`, `Jack Mic`) — the ROM has no RIL, so
telephony audio isn't reachable anyway.

### 8. Boot crash with the sound/camera kernel (fixed)

The first build of this pass **boot-looped** (vibrate → logo → reset). Root
cause: the MAX8906 PMIC's i2c devices were registered with the **8-bit** IDs
(0xD0/0x8E/0x78/0x68) as if they were 7-bit addresses. The `max8906` driver
matches them via `client->addr << 1`, so the **GPM block (0x78) never got a
client**, and the new audio machine driver's mic-bias path
(`Set_MAX8906_PM_REG(WMEMEN, …)` → `pmic_read` → `max8906_read`)
dereferenced the NULL client at ASoC card init → panic → reset. The old
AK4671 machine driver never touched the PMIC, which is why the previous
kernel booted fine.

Fixed in `arch/arm/mach-s3c64xx/mach-gt_s8000.c` + `drivers/misc/max8906.c`:

- `jet_pmic_i2c_devs` now registers the real 7-bit addresses
  **0x68 / 0x47 / 0x3C / 0x34** (= 8-bit 0xD0 RTC / 0x8E ADC / 0x78 GPM /
  0x68 APM), matching the KB-JetDroid board file.
- `pmic_read`/`pmic_write` fail gracefully when a PMIC client isn't
  registered (instead of NULL-dereferencing), and `max8906_probe` returns 0
  (previously an uninitialized `ret`).

## SD card layout (as installed)

| Partition | Size | FS | Use |
|-----------|------|----|----|
| 1 | 1850 MB | ext2 (label `jetdroid`) | JetDroid ROM (rootfs, loaded by JetQi) |
| 2 | rest (~27.7 GB) | FAT32 LBA (label `JETSD`) | Storage, visible to stock OS and Android `/mnt/sdcard` |

## How to boot / verify

1. Unplug USB, power the phone off.
2. Boot Android with the JetQi combo: **Call + Power**.
3. You should see the new white SAMSUNG boot logo + light sweep animation.
4. Check the status bar: battery icon should now track the real level;
   plug in the charger — the bolt animation appears, "Charging" in Settings.
5. Settings → About phone → CyanogenMod version unchanged (this is still
   CM 7.1); the kernel is now `3.0.31+` (`uname -r` in Terminal Emulator).

## Rollback (everything is reversible)

- **Kernel**: copy the old `zImage` back to the ext2 partition root and
  reboot (stock OS is never touched; JetQi always boots from the card).
- **Whole ROM**: re-extract the original CM7.1 zip to the ext2 partition.
- **Boot fails?** Just boot the stock OS normally (power on without the
  combo) — the phone's original firmware is untouched.

## Known limitations (unchanged from before)

- SIM / cellular does not work in Android (no RIL driver for the Jet's
  modem) — this is a JetDroid platform limitation, unchanged by this build.
- Battery capacity curve is initially the Spica-derived lookup table; if
  your reported percentage is off, calibrate as described above.
