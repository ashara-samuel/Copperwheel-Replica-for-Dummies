# KopaWii Replica

An interactive, single-file web replica of the **KopaWii** NYSC CDS clearance dashboard used by corps members at **Eti-Osa 1 Local Government, Lagos**.

Built as a self-contained `index.html` — no build step, no dependencies to install. Just open the file (or host it anywhere static).

## Features

- **Faithful UI** — Home (Events + Updates/clearance floor), History (day strip + analytics), News (All/New/Read), and Profile screens, in the NYSC dark-green theme.
- **Floating edit menu (FAB)** — a bottom-right button opens a panel where anyone can personalise the dashboard:
  - Name
  - State code (e.g. `LA/26B/21239`)
  - Month & year (e.g. `December 2026`)
  - Clearance type (e.g. `Monthly Clearance 26B2`)
  - Queue number (stepper, 1–50)
  - Date — via a **full month calendar** picker
- **Real, scannable clearance QR** — the QR encodes the live KopaWii token format:

  ```
  MYKOPA:CLEARANCE:<uuid>:<number>
  ```

  By default it shows a replica token. Using the **Scan** (camera) or **Upload** (image) option in the edit menu, a corps member can load their **own real KopaWii QR**; the replica then re-encodes their exact token so an exco can scan it to sign them out in the real database.

## Tech

- Plain HTML/CSS/JS, mobile-first (max-width 430px).
- [`qrcodejs`](https://github.com/davidshimjs/qrcodejs) (via cdnjs) to generate the QR.
- [`jsQR`](https://github.com/cozmo/jsQR) (via cdnjs) to decode a scanned/uploaded QR.
- Camera scanning uses `getUserMedia`; an image-upload fallback is provided for when the camera is unavailable.

## Notes

- The loaded QR token is effectively a clearance credential — keep screenshots of it private.
- This is a personal replica/clone for learning and convenience; it is not affiliated with the official KopaWii app or the NYSC.
