---
layout: default
title: Privacy Policy
description: How the Discfall 7 app handles data.
---
# Privacy Policy

**Effective date:** {{ site.policy_effective_date }}

This policy explains what data the Android game **Discfall 7** (the "App") uses, why, and the choices you have. The App is developed and published by **{{ site.legal_name }}** ({{ site.legal_country }}) under the name {{ site.developer }} ("we", "us").

## Data controller

The controller of personal data processed for the App is **{{ site.legal_name }}**, a company registered in {{ site.legal_country }}{% if site.legal_registry_code != "" %} (registry code {{ site.legal_registry_code }}){% endif %}{% if site.legal_address != "" %}, {{ site.legal_address }}{% endif %}. Contact for all privacy matters: **[{{ site.support_email }}](mailto:{{ site.support_email }})**.

We do not run our own servers for the App. We do not ask for your name, e-mail address, phone number, location, contacts, photos or files. The App does not require an account. The services listed below are provided by Google and process some data when the App uses them.

## 1. Data stored only on your device

- **Game progress and settings:** saved games, scores and statistics, achievements, sound and display settings, the tutorial state and whether you bought "Remove Ads". This data is stored locally. It is removed when you clear the App's data or uninstall the App (Android device backup may keep a copy if you turned backup on).
- **Player ID:** a random identifier created by the App on first launch and shown in Settings. It is stored on your device, is not linked to your identity and is not sent to us, to Google or to any analytics service by the App. It is used for two things only: you may choose to quote it when you contact support, so we can look into a problem; and, in cases of abuse or fraud (for example purchase chargebacks), we can add it to a block list that the App downloads through Firebase Remote Config and compares on your device (see section 3).
- **Reminders:** reminder notifications are scheduled on your device. Scheduling them sends no data anywhere. You can turn them off in the App's Settings or in Android settings.

## 2. Advertising (Google AdMob)

The free version of the App shows ads served by **Google AdMob**. To show ads, measure them and prevent fraud, the Google Mobile Ads SDK collects and shares with Google: your device's advertising ID, IP address, device and app information (such as model, OS version, language, app version), ad interactions and diagnostic data. Depending on your choices and where you live, ads may be personalised or non-personalised.

- **Consent:** in the European Economic Area, the United Kingdom and Switzerland, the App asks for your consent through Google's User Messaging Platform (UMP) before personalised ads and related data processing. In US states with privacy laws, the same tool lets you opt out of the sale or sharing of personal information and targeted advertising. You can change your choice at any time in **Settings &gt; Privacy options** (shown where these rules apply).
- **Advertising ID:** you can reset or delete your advertising ID in Android settings (Settings &gt; Privacy &gt; Ads).
- **Remove Ads:** after the one-time "Remove Ads" purchase, the App no longer loads ads.

Google's use of this data is described in its policies: <https://policies.google.com/technologies/ads> and <https://policies.google.com/privacy>.

## 3. Analytics, crash reports and remote configuration (Google Firebase)

- **Firebase Analytics** records how the App is used: for example app and session start, game start and end with mode, score, level and longest chain, level ups, board clears, ads shown, purchase results (success, cancelled, failed, restored), answers to the rating and notification prompts, and taps on reminders. It also processes an app-instance identifier, device model, OS version, app version, language and approximate country (derived from the IP address). We use it to understand which features are used and to balance the game. Analytics storage follows your consent choice where consent is required (Google Consent Mode).
- **Analytics data is pseudonymous:** it is tied to the Firebase app-instance identifier, which is random and specific to this installation. The App does not send your Player ID, your Play Games ID, your name or your e-mail address to Analytics, so we cannot look up or single out your analytics data from any of them. To limit or end analytics collection: withdraw or change consent in **Settings &gt; Privacy options** (where shown); to reset the identifier, clear the App's data or reinstall the App (a new app-instance identifier is created and the old data is no longer linked to your device).
- **Firebase Crashlytics** collects crash reports when the App crashes: stack traces, device model, OS version, app version, free memory and disk space, and a Crashlytics installation identifier. We use it only to find and fix bugs. Crash reports are kept for 90 days.
- **Firebase Remote Config** lets us change game settings (for example ad frequency or a required minimum version) without an update. To fetch the settings, the App sends a Firebase installation identifier and app information to Google. The settings can include the block list of Player IDs described in section 1; the App downloads the whole list and checks it on your device, so your Player ID is not sent.

Firebase data is processed by Google as our service provider: <https://firebase.google.com/support/privacy>.

## 4. Google Play Games Services

If you are signed in to **Google Play Games**, the App uses it for achievements, leaderboards and a cloud copy of your progress (Saved Games). The App receives your Play Games player ID and display name (and the display names and scores of the players shown on the leaderboards it opens), and sends your scores, unlocked achievements and a progress summary (statistics per mode, unlocked achievements and the highest level reached) to Google so they appear in your Play Games profile and on public leaderboards and can be restored on another device. The progress summary does not contain your Player ID or settings. Your leaderboard entries are visible to other players according to your Play Games profile settings. You can manage or delete this data in the Play Games app or in your Google Account. See <https://policies.google.com/privacy>.

## 5. Purchases (Google Play Billing)

The "Remove Ads" purchase is processed by **Google Play**. We never see your payment details. The App receives purchase information from Google Play (product, purchase token, order status) and checks it on your device to unlock the purchase. Refunds follow Google Play's policies.

## 6. In-app reviews, updates and support e-mails

When the App asks for a rating, it uses the Google Play In-App Review API; your review goes directly to Google Play. When an update is required, the App may use the Google Play In-App Updates API.

If you e-mail us, we receive your e-mail address and whatever you include in the message (for example your Player ID). We use it only to answer you.

## 7. Legal bases (GDPR)

Where the EU or UK GDPR applies, we rely on these legal bases:

- **Consent** (Art. 6(1)(a)): personalised ads and storing or reading advertising information on your device; analytics where consent is required. You can withdraw consent at any time in **Settings &gt; Privacy options**; this does not affect processing done before.
- **Contract** (Art. 6(1)(b)): providing the App and the features you choose to use, such as saving progress, Play Games and delivering your purchase.
- **Legitimate interests** (Art. 6(1)(f)): crash reports and remote configuration to keep the App stable and secure, non-personalised or limited ads to fund the free version where the law allows them without consent, and answering support e-mails. You can object to this processing by contacting us.

## 8. Sharing

We do not sell your personal data. Data is shared only with the Google services described above, which act under their own terms or as our service providers. Sharing your score uses Android's share sheet; you choose the app and the content is sent only when you confirm.

## 9. Security and international transfers

Data sent by the App to Google services is encrypted in transit (HTTPS/TLS). Google may process data in the United States and other countries outside the European Economic Area. Such transfers rely on the EU-U.S. Data Privacy Framework, under which Google LLC is certified, and on the European Commission's Standard Contractual Clauses.

## 10. Retention and deletion

- Local data: until you clear the App's data or uninstall it.
- Analytics: event data is kept for the period set in Google Analytics, at most 14 months, then deleted automatically.
- Crash reports: 90 days.
- Support e-mails: as long as needed to handle your request.
- Play Games data: until you delete it in Play Games or your Google Account.
- Analytics deletion: because analytics data is tied only to a random app-instance identifier, we cannot find it from your Player ID or e-mail. You can stop or limit collection by withdrawing consent in **Settings &gt; Privacy options** (where shown) and reset the identifier by clearing the App's data or reinstalling it; older data is then no longer linked to your device and is deleted at the end of the retention period. Questions: {{ site.support_email }}.

## 11. Your rights

Depending on where you live (for example under the GDPR, UK GDPR or US state laws), you may have the right to access, correct, delete or port your data, to object to or restrict processing, and to withdraw consent at any time (Settings &gt; Privacy options). Because we do not hold an account for you, most requests are handled through the controls above; for anything else contact {{ site.support_email }}. We answer within one month.

You also have the right to lodge a complaint with a data protection supervisory authority. Our lead authority is the Estonian Data Protection Inspectorate (Andmekaitse Inspektsioon, <https://www.aki.ee>); you may also contact the authority in your own country.

## 12. Children

The App is intended for people aged 13 and older and is not directed at children. We do not knowingly collect personal data from children under 13. If you believe a child has used the App and data was collected, contact us and we will help remove it.

## 13. Permissions the App uses

Internet and network state (ads, analytics, purchases, Play Games), notifications (reminders, only after you allow them on Android 13 and later), run at startup (to keep scheduled reminders after a restart), vibration (reminders), short background work (wake lock, used by the Google SDKs), advertising ID and Android ad-services APIs (ads and ad measurement), Google Play install referrer (ad and analytics attribution) and Google Play billing (purchases). The App does not request location, camera, microphone, contacts, storage, phone or account access.

## 14. Changes

If we change this policy, we will update this page and the effective date. When the change is significant, the App will ask you to review the updated terms.

## 15. Contact

{{ site.legal_name }} ({{ site.legal_country }}), e-mail: **[{{ site.support_email }}](mailto:{{ site.support_email }})**
