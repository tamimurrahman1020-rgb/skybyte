# Privacy Policy — Clock

**Last updated:** December 10, 2026
**Developer:** SkyByte Studios
**Contact:** skybytestudio2@gmail.com

## 1. The short version

Clock is an offline-first clock app. You do not need an account, and we do not collect, sell or share your personal data. Your alarms, preferences and imported ringtones are stored only on your device.

## 2. Information stored on your device

Alarms (time, repeat days, label, snooze, vibration and ringtone choice), app settings (theme, 12/24-hour format, default snooze, alarm volume), world-clock cities and your Terms acceptance are saved in the app's private storage using Android SharedPreferences / iOS UserDefaults.

When you choose an audio file as a ringtone, a copy is placed in the app's private documents folder. The original file is never modified.

## 3. Information we never collect

No name, email, phone number or contacts. No location tracking. No advertising identifiers. No analytics or crash-reporting SDKs are bundled with this app.

## 4. Permissions and why they are needed

- **Notifications (Android 13+ / iOS):** to show alarms and timer alerts, including when the screen is locked.
- **Foreground service, full-screen alerts and battery optimization (Android):** the clock uses a short foreground service to play the looping alarm and light up the lock screen. Setting Clock to "Unrestricted" lets it ring while the phone is charging or in Doze.
- **Alarms & reminders / exact alarms (Android 12+):** so an alarm rings at the exact minute you chose. If denied, alarms fall back to an inexact schedule that the system may delay slightly.
- **Vibration (Android):** to buzz the phone while an alarm rings, when you have enabled vibration for that alarm.
- **File access:** when you pick a ringtone, the system file picker grants temporary read access to that one file. Clock copies it into private app storage. No broad storage permission is requested.

## 5. Third-party services

Clock makes no network requests. The Inter typeface is bundled inside the app package (the Google Fonts runtime download is disabled), so your alarms, settings and imported ringtones never leave the device.

## 6. Data retention and deletion

All data remains on your device for as long as the app is installed. Deleting an alarm removes its imported ringtone file if no other alarm uses it. Uninstalling Clock, or clearing its storage in system settings, permanently removes every alarm, setting and imported file. We cannot recover this data because we never receive it.

## 7. Children's privacy

Clock does not knowingly collect information from anyone, including children under 13. The app has no social features, ads or accounts.

## 8. Security

Your data is protected by the operating system's app sandbox. Imported ringtones stay inside the app-private directory, which other apps cannot read without root access.

## 9. Changes to this policy

If a future version adds an online feature, this policy will be updated and the new text will be shown in-app before the feature is used.

## 10. Contact

For privacy questions write to skybytestudio2@gmail.com. We aim to reply within seven days.

---

Also read our [Terms of Use](terms.html). SkyByte Studios — simple, private, reliable.
