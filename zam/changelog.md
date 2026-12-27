# Zenit Align Mini – Changelog

Each section lists what changed since the version before it. The update file
of every version on offer is attached to its
[release](https://github.com/Zenit-Astronomy/Firmware/releases).

## 0.1.0 – 2026-12-30

Release: [zam-0.1.0](https://github.com/Zenit-Astronomy/Firmware/releases/tag/zam-0.1.0) ·
Update file: `zenit-align-mini-0.1.0-fa2096e-20261230.raucb`

The first release. It replaces the release candidates below, which are no
longer offered for download, and lists what changed since 0.1.0-rc3.

### Updating from a release candidate

- Install the update file from the unit's update page as before.
- At its first start, 0.1.0 resets the unit to factory settings once: the
  settings, Wi-Fi networks, passwords, location, calibrations and logs are
  erased. The hotspot gets a new password, shown on the display's NETWORK
  page.
- The web interface now opens over HTTPS. The browser warns once, because
  the unit signs its own certificate. The first browser sets the web
  password, which may not be a common one, and you confirm it by holding the
  unit's button.
- The motor controller needs new firmware (0.2.8, included). Install it when
  the update page offers it: the mount does not move until then.
- Calibrate the unit again, the level first.
- A unit on 0.1.0 does not go back to a release candidate.

### New

- Visual astronomy: go to an object from the offline catalogue (12,159
  deep-sky objects, 1,680 stars, the Moon and the planets) and track it,
  guided by the camera, with a telescope in alt-az mode. Fine centring moves
  in 5″ steps, and a long press on the live picture goes to the object there.
- Visual rigs: measure each telescope's offset from the camera once, so
  objects land in the eyepiece.
- Backlash compensation: the unit measures the gear play of each axis in each
  direction and takes it up only where an axis turns round.
- Sounds, and *Find the device*, which beeps until you stop it.
- A secure connection: the unit's certificate can be installed on a phone or
  computer (Settings → Connection → Secure connection), and browsers then
  open the unit without a warning.
- Wi-Fi: a QR code on the display joins the hotspot; on a home network, the
  router's WPS button joins it. Saved networks are listed and can be deleted.
- The device label on the display and in the web interface: serial number,
  versions and regulatory marks.
- Backup and restore of the settings, the location, the rigs and the
  calibrations.
- A security log of sign-ins, pairings, factory resets and updates, and a
  privacy notice.
- A notice on Home and in Settings when a newer firmware is out. The browser
  asks GitHub once a day, as the privacy notice says.
- A factory reset from the unit's button; a reset started in the web
  interface is confirmed on the unit.
- Security updates until at least December 2031.

### Improved

- Polar alignment takes up the gear play and checks a long move again.
- Blind mode aligns from the compass and the level alone: a rough alignment
  for daytime.
- Compass calibration takes the camera's heading from a phone's compass or
  from the stars.
- Move axes: hold an arrow to move, at speeds from very fine to fast.
- Fainter stars at night: the IMX327 camera switches to high conversion gain,
  and SmartSens cameras no longer flatten star cores. The live picture is
  grey, with less banding.
- The update page offers every newer controller firmware the system brings.
- A lost home network is joined again; if it does not come back, the
  hotspot does.
- Each unit has its own hotspot password of twelve letters and digits.
- A web or hotspot password that is too easy to guess is refused: a common
  one, a run such as 12345678, a short group repeated or the product's name.
- Wi-Fi uses channels 1 to 11 in every country.
- Updated base system, Linux kernel and bootloader.
- Encrypted system partitions, services with the least privileges they need
  and a hardened kernel.
- A plate solve that fails says only that the camera could not tell where it
  points, without guessing at a lens cap or clouds.

### Fixed

- *Solve now* during polar alignment no longer switches the unit to visual
  astronomy.
- A click or hold on the display's network page is no longer refused while
  the unit checks the Wi-Fi.
- A stopped WPS search no longer drops the home network that comes back.
- A factory reset also removes every calibration.
- After a failed update, the unit falls back to the previous system with that
  system's own kernel.

## 0.1.0-rc3 – 2026-11-13

### New

- Polar alignment in the southern hemisphere: the device aligns to the south
  celestial pole when it is south of the equator.
- Polar alignment at low latitudes: when the pole is low in the sky, the mount
  raises the scope quickly and reliably through its lowest range.
- Support for a second camera module. The fitted camera is detected
  automatically at startup.
- Redesigned web interface for phone and desktop, in English, German, Czech
  and Chinese.
- Password protection for remote access to the web interface; the hotspot
  password can now be changed.
- The display shows calibration progress and readings, and a dedicated screen
  while the mount is moving.
- The device asks to update the mount controller when its firmware is outdated.

### Improved

- Compass calibration returns to its starting position, stays within the
  mount's rotation range and checks its result again.
- The level check no longer mistakes small resting vibrations for movement.
- Faster automatic exposure, with exposures of up to 3 seconds.
- The update page shows the installed version and the reason when an update
  fails.
- Updated base system and Linux kernel.

### Fixed

- Small GPS position changes no longer invalidate a plate solve.
- A plate solve that cannot be used no longer breaks the home page.
- WiFi stays responsive over long sessions.
- The status LED works again.
- The hotspot works with more phones and tablets.
- A factory reset also removes the hotspot settings and the web password.

## 0.1.0-rc2 – 2026-10-26

### New

- Motor speed setting: slow, medium or fast.
- The settings show the name and version of the installed system.
- A manually entered location is kept and used until GPS has a position. A
  phone's location is checked against a trusted time, and the last known
  coordinates can be used again.

### Fixed

- WiFi starts in the mode chosen by the user (hotspot or home network).
- A manually entered location is always applied.
- The first plate solve after a movement uses a fresh camera frame.
- Updates: late messages are kept in the update log, and the restart button is
  always available.
- Recovering the system no longer depends on the state of the mount
  controller.
- Disabled switches display correctly, and the status refresh only appears
  after 10 seconds without an answer.

## 0.1.0-rc1 – 2026-10-26

- First release candidate of the Zenit Align Mini firmware.
