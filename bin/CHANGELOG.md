# 📜 SVA-Fencing-Tester – Version History & Changelog

This file documents the release history, firmware builds, and corresponding webapp/LittleFS updates for the SVA-Fencing-Tester initiative.

---

## 🛠️ Current Development Phase (Under Construction)

### [0.8.2+122] - 2026-12-23
* Multi-target LTOTA3 bundle for N8R8 and N16R8 with Arduino-ESP32 3.3.12 and PsychicHttp 2.2.0.
* Authenticated AES-GCM protection for Wi-Fi and administrator passwords in new configuration exports; plaintext and legacy XOR imports remain supported. Update the receiving device before importing a new AES export.
* WebSocket compatibility and reconnection handling, file-response status fixes, and preserved configuration-page accordion state.
* Faster normal startup: hold the touchscreen during startup to request SD OTA and recovery.

### [0.8.1+119] - 2026-12-22
* Updated multi-target development bundle for N8R8 and N16R8.

### [0.8.0+117] - 2026-12-21
* Multi-target LTOTA3 bundle for N8R8 and N16R8, with updated firmware and web app.
* Encrypted, redundant FRAM parameters and provisioning support.
* The earlier 0.7.0 test bundle was removed because it is incompatible with the new FRAM format.

### [0.7.0+71] - 2026-08-17
* **Firmware (ESP32):**
  * empty test file
* **Webapp & LittleFS:**
  * empty test file
* **Testing:**
  * test repo connection

---

## 📋 Release Format & Versioning Rules

We use a specific versioning structure tailored to our automated pre- and post-build system:
`SVA-Fencing-Tester.[BRANCH]_[MAJOR].[MINOR].[PATCH]+[BUILD]_[YYYY-MM-DD]_[HH]_[MM].ota`

* **Format Type:** Combined bundle containing target-specific firmware payloads and shared web files.
* **Delivery:** Clients connect to the offline device Access Point, fetch the `version.json` from this repository via their active internet connection, and download the `.ota` package to flash the device locally.

---

## 🛡️ Failsafe & Recovery Matrix

The currently published multi-target bundle includes the firmware and its matching web assets. Earlier bundles with the previous FRAM format are not compatible; see the update and recovery instructions before using an older version.
