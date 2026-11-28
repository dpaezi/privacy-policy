# Sismo Chile — Privacy Policy

_Last updated: November 27, 2026_

This Privacy Policy describes how Sismo Chile ("the app", "we", "us") handles your information when you use the Android application Sismo Chile, published on Google Play.

## 1. Summary

- **We do not operate user accounts.** Sismo Chile displays publicly available seismic data (Universidad de Chile's CSN and the USGS). There is no sign-up, no profile and no personal data that you provide to us.
- **We collect anonymous usage analytics** through Google Firebase (Analytics) to understand how the app is used and improve it.
- **The app is ad-supported.** Banner ads are served by Google AdMob, which uses device identifiers (the Android advertising ID) and approximate location to serve and measure ads.
- **We do not sell your data.** We do not collect precise location, contacts, photos, or microphone/camera data.

## 2. Data stored on your device (local)

The app keeps a local database on your phone containing:

- Earthquake reports downloaded from public seismic sources (magnitude, location, time, depth) cached for offline browsing.
- Your notification preferences (minimum magnitude, scope).

This is public earthquake data and app settings — **not personal information**. It never leaves your device unless you explicitly use the share feature to send a report yourself. **Deleting the app deletes all of this data.**

## 3. Data collected automatically

### Firebase Analytics
- **What:** anonymous, aggregated usage events (e.g., screens viewed, app opens, feature usage).
- **Why:** to understand which features matter so we can prioritize improvements.
- **What we do NOT collect:** the content of what you view is aggregated; analytics events are not linked to your identity.

### Advertising (Google AdMob)
- **What:** a banner ad shown in the earthquake list. AdMob may collect and use your Android advertising ID, approximate location (derived from your IP address), device characteristics, and ad interaction data.
- **Why:** to serve ads, limit how often you see the same ad, and detect invalid traffic (fraud prevention).
- **Shared:** yes — advertising data is shared with Google as the ads platform. The app does not share data with any other third party.

Google's handling of this data is described in Google's Privacy Policy (https://policies.google.com/privacy) and in Google's Ads help documentation (https://policies.google.com/technologies/ads).

## 4. Network requests

The app downloads public earthquake data from:

- CSN — Centro Sismológico Nacional, Universidad de Chile
- USGS — United States Geological Survey
- A static JSON data file hosted by the developer on Cloudflare R2

These are one-way downloads (HTTP GET requests). No personal information is transmitted by the app. As with any internet request, the contacted servers can see your IP address.

## 5. Notifications

Earthquake notifications are generated **locally on your device** by the app's background sync. The app does not use a push messaging service, does not register push tokens, and does not send your device identifiers anywhere to deliver notifications. The `POST_NOTIFICATIONS` permission is requested on Android 13+ to allow these local notifications.

## 6. Data we do not collect

- We do not require or collect an account, name, email address or phone number.
- We do not collect your precise location. The app requests **no location permissions**.
- We do not collect contacts, photos, microphone or camera data.
- We do not sell personal information or share it with third parties other than the Google services described above.

## 7. Children

Sismo Chile is not directed at children under 13. We do not knowingly collect personal information from children. The app's target audience is 13 and over.

## 8. Your choices

- **Local data:** uninstall the app to permanently remove the local database and preferences.
- **Ad personalization:** you can reset or delete your advertising ID and turn on "delete/reset advertising ID" options from Android **Settings → Google → Ads**, or opt out of ad personalization from your Google Account (https://adssettings.google.com).
- **Analytics:** you can contact us at the email below to request assistance disabling analytics collection.
- **Data deletion requests:** contact us and we will assist with any deletion request related to data held by the Google services described above.

## 9. Changes to this policy

We may update this policy when the app changes. Updates will be posted on this page with a new "last updated" date.

## 10. Contact

Questions about this policy or your data:

- Email: **dpaez.dev@gmail.com**
- GitHub issues: https://github.com/dpaezi/sismochile/issues
