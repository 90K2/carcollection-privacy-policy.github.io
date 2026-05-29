# Privacy Policy — Mr. Collector: Car Collection

**Last updated:** May 29, 2026

## 1. Overview

Mr. Collector: Car Collection ("the App") is a personal collection management app for die-cast car models. This Privacy Policy explains what data the App accesses, how it is used, and your rights as a user.

**The App does not collect, transmit, or share any personal data with third parties.**

---

## 2. Data Stored on Your Device

All data entered in the App is stored **locally on your device** in an encrypted Room (SQLite) database. This includes:

- Car model details (brand, model, year, color, vendor, series type, etc.)
- Car photos (stored as binary data in the local database)
- Collection names and organization
- Purchase information (price, date) — entered voluntarily
- User preferences and app settings

This data never leaves your device unless you explicitly export or share it.

---

## 3. Camera and Photo Access

The App requests camera access **only** for the following purposes:

- Taking photos of your die-cast cars to attach to collection entries
- Optionally using on-device ML-based car model recognition (ML Kit) to assist with filling in car details automatically

**Image processing is performed entirely on-device.** No images or camera data are uploaded to any server.

Photo library access (if granted) is used solely to let you pick an existing image for a car entry.

---

## 4. Feedback and Crash Reports

The App includes an optional feedback feature that allows you to send an email to the developer. This is triggered **only by your explicit action** (tapping "Send Feedback").

When you submit feedback, the following device information may be included in the email **with your knowledge and consent**:

- Android version and device model
- App version
- Optional crash report (if a crash occurred before submitting feedback)

This email is sent directly from your device using your chosen email client. **No data is sent automatically or in the background.**

---

## 5. Permissions Summary

| Permission | Purpose |
|---|---|
| `CAMERA` | Taking photos of cars, on-device model recognition |
| `READ_EXTERNAL_STORAGE` / `READ_MEDIA_IMAGES` | Picking photos from the gallery |
| `WRITE_EXTERNAL_STORAGE` (Android ≤ 9) | Saving exported data (if applicable) |

No other permissions are requested or used.

---

## 6. Third-Party SDKs

The App uses the following on-device SDKs:

| SDK | Purpose | Data sent externally |
|---|---|---|
| Google ML Kit | On-device text recognition and object detection | None |
| OpenCV | On-device image processing | None |
| MPAndroidChart | Rendering statistics charts | None |
| Jetpack / Room | Local database | None |

None of these SDKs transmit data to external servers in the context of this App.

---

## 7. Children's Privacy

The App does not knowingly collect any information from children under 13. The App does not collect any personal information from any user.

---

## 8. Data Security

All collection data is stored locally on your device and is subject to your device's own security measures (screen lock, encryption). The developer does not have access to any data on your device.

---

## 9. Your Rights

Since all data is stored locally on your device, you have full control over it:

- **Access & export**: view all your data within the App
- **Deletion**: delete individual entries or the entire collection at any time
- **Full removal**: uninstalling the App permanently deletes all associated data from your device

---

## 10. Changes to This Policy

If this policy is updated, the new version will be published at the same URL and the "Last updated" date will be revised. Continued use of the App after changes constitutes acceptance of the updated policy.

---

## 11. Contact

If you have any questions about this Privacy Policy, please contact:

**Email:** [elvanjah@gmail.com]

---

*This privacy policy applies to the Android version of Mr. Collector: Car Collection published on Google Play.*
