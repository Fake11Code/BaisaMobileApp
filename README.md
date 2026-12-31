<div align="center">

<img src="images/icon.png" width="96" alt="Baisa app icon">

# Baisa · بيسة

**Personal finance for Oman. Private, bilingual and built around your salary day.**

[Download](#download) · [Install on Android](#install-on-android) · [Install on iPhone](#install-on-iphone) · [Privacy](#privacy) · [العربية](README.ar.md)

<img src="images/home-en.png" width="24%" alt="Home screen with balance and spending"> <img src="images/confirm-en.png" width="24%" alt="Confirming a payment read from a bank message"> <img src="images/jamiya-en.png" width="24%" alt="Jamiya and debts"> <img src="images/home-ar.png" width="24%" alt="Home screen in Arabic">

</div>

## About

Baisa tracks what you earn, spend and owe in Omani rial, from one salary day to the next. It can read payment messages from your bank and add them to your budgets. Everything stays on your phone.

## Features

- **Salary cycle:** balances, spending and budgets run from salary day to salary day, not by calendar month.
- **Payments from bank messages:** Baisa reads the amount and shop from the bank's SMS. Unclear payments wait for you to confirm them, and Baisa remembers the category you choose for each shop.
- **Budgets:** set a limit per category and get an alert at 80% and at the limit.
- **Jamiya, installments and debts:** track payments and your payout month, with a reminder on each due day.
- **Several accounts:** link each account to its bank and record transfers between them.
- **Arabic and English:** switch at any time. Amounts can be hidden with one tap.

Bank messages are recognised from Bank Muscat, Sohar International, National Bank of Oman (NBO) and Bank Dhofar.

## Download

| Phone | Requires | Status | File |
|---|---|---|---|
| **Android** | Android 7.0 or later | Released | [Baisa-1.1.0-Android.apk](https://github.com/Fake11Code/BaisaMobileApp/releases/download/v1.1.0/Baisa-1.1.0-Android.apk) |
| **iPhone** | iOS 13 or later; automatic payments need iOS 17 or later | Preview | [Baisa-1.1.0-iPhone.ipa](https://github.com/Fake11Code/BaisaMobileApp/releases/download/v1.1.0/Baisa-1.1.0-iPhone.ipa) |

Release notes and checksums are on the [Releases page](https://github.com/Fake11Code/BaisaMobileApp/releases). Download Baisa only from this repository.

## Install on Android

1. On your phone, download the **APK** file above and open it.
2. If Android asks, allow your browser to install apps, then go back and tap **Install**.
3. Open **Baisa**.

**If Google Play Protect stops the installation:** this can happen because Baisa is installed from outside Google Play and can read SMS. If you see **More details**, tap it, then **Install anyway**. If that option does not appear, your phone does not allow this installation.

### Turn on automatic payments

1. On the Home screen, find **Add payments automatically** and tap **Turn on**. You can also use **Settings → Bank messages**.
2. Allow SMS access.
3. Choose whether to add new payments only, or this salary cycle's payments too. Choose **New ones only** if the balance you entered already includes the earlier payments.

**If Android blocks SMS access** (Android 13 and later):

1. Open the phone's **Settings → Apps → Baisa**.
2. Tap **⋮**, then **Allow restricted settings**.
3. Tap **Permissions → SMS → Allow**, then turn the feature on again in Baisa.

## Install on iPhone

> [!IMPORTANT]
> The iPhone version is a **preview**. It has been tested on an iPhone simulator, but not yet on a physical iPhone. It is not on the App Store, so you install it from a computer with your own Apple ID.

You need a Windows PC or Mac, a cable, and [Sideloadly](https://sideloadly.io/), a free third-party tool. On Windows, Sideloadly also needs the versions of iTunes and iCloud from Apple's website, not the Microsoft Store.

1. Download the **IPA** file above to your computer.
2. Connect the iPhone, unlock it and tap **Trust**.
3. Open Sideloadly, drag in the IPA file, enter your Apple ID and start the installation.
4. On the iPhone, open **Settings → General → VPN & Device Management**, tap your Apple ID, then **Trust**.
5. On iOS 16 or later, turn on **Settings → Privacy & Security → Developer Mode**. The iPhone restarts.
6. Open **Baisa**.

**Good to know**

- With a free Apple ID, the app stops opening after 7 days until it is refreshed. Sideloadly can do this automatically. Install over the existing app; do not delete it first, because that erases your data.
- Sideloadly is not part of Baisa. If you prefer not to enter your main Apple ID, use a separate one.

### Turn on automatic payments

Apple does not let apps read messages. Instead, the iPhone's own **Shortcuts** app can pass bank messages to Baisa.

1. In Baisa, open **Settings → Bank messages**.
2. Choose your iOS version and follow the steps shown. It takes about two minutes.
3. When the first message arrives, that screen changes to **Working**.

On iPhone, every payment waits for you to confirm it. You can also add a payment by hand with **Settings → Paste a bank message**.

## First-time setup

1. Choose Arabic or English.
2. Choose your salary day.
3. Enter an account name and its current balance.
4. On the Home screen, add a budget for each category you want to watch.
5. If you have more than one account, open **Settings**, add them and choose the bank for each one.

## Privacy

- **Your data stays on your phone.** Baisa has no accounts, advertising or tracking.
- **No internet access on Android.** The app does not request the internet permission, so it cannot send your data anywhere.
- **SMS access is optional.** Everything else works without it.

> [!WARNING]
> There is no backup yet. Deleting the app or losing the phone erases your data.

## Known limitations

- Banks do not publish the wording of their messages and may change it, so some payments may be missed or misread. Compare your balance with your bank from time to time.
- Baisa is a tracking tool. It does not connect to your bank and cannot move money.

## Updating

Download the new file and install it over the existing app. Your data stays. If the phone refuses the update, do not uninstall Baisa; [report the problem](https://github.com/Fake11Code/BaisaMobileApp/issues) first.

## Support

[Open an issue](https://github.com/Fake11Code/BaisaMobileApp/issues) with your phone model, system version and what happened.

Issues are public. If you include a bank message, first remove names, card and account numbers, and balances.

---

<sub>Baisa is independent and is not affiliated with or endorsed by any bank. Bank names belong to their owners.</sub>
