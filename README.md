<div align="center">

<img src="images/icon.png" width="96" alt="Baisa app icon">

# Baisa · بيسة

**Personal finance for Oman. Private, bilingual and built around your salary day.**

[Download](#download) · [Install on Android](#install-on-android) · [Install on iPhone](#install-on-iphone) · [Privacy](#privacy) · [العربية](README.ar.md)

<img src="images/home-en.png" width="24%" alt="Home screen"> <img src="images/surplus-en.png" width="24%" alt="Money left over from the monthly budget"> <img src="images/confirm-en.png" width="24%" alt="Confirming a payment read from a bank message"> <img src="images/bills-en.png" width="24%" alt="Monthly bills and jamiya">

</div>

## About

Baisa tracks what you earn, spend and owe in Omani rial, from one salary day to the next. It can read payment messages from your bank and add them to your budgets. Your data is kept on your phone, and on Android you can also save a copy to the cloud.

## Features

- **Salary cycle:** balances, spending and budgets run from salary day to salary day, not by calendar month.
- **Payments from bank messages:** Baisa reads the amount and shop from the bank's SMS. Unclear payments wait for you to confirm them, and Baisa remembers the category you choose for each shop.
- **Safe to spend per day (Android):** see how much you can spend each day until your salary, after the payments still to come. Work it out from all your accounts, from the accounts you choose, or from a monthly amount.
- **Money left over (Android):** when you stay inside your weekly or monthly budget, your report celebrates it. Add what is left to the new month or put it in a savings account, by hand or automatically.
- **Daily and weekly limits (Android):** get an alert at 80% and at the limit.
- **Budgets:** set a limit per category and get an alert at 80% and at the limit.
- **Monthly bills (Android):** add rent, internet, electricity and more, get a reminder on the due day, and mark each one as paid.
- **Weekly and monthly reports (Android):** a short story showing what you spent and where it went.
- **Earlier months and filters (Android):** look back at any salary month, and filter transactions by category, account, date and amount.
- **How Baisa behaves (Android):** one part of Settings for everything Baisa does by itself.
- **Jamiya, installments and debts:** track payments and your payout month, with a reminder on each due day.
- **Several accounts:** link each account to its bank and record transfers between them.
- **Cloud backup (Android, optional):** sign in with Google to save your data and get it back on a new phone.
- **One-tap updates (Android):** Baisa tells you when a new version is available here, and installs it when you tap **Update**. After each update, a short note shows what is new.
- **Light and dark mode (Android):** choose one, or follow the phone.
- **Omani rial sign (Android):** amounts show the official rial sign. You can switch to the letters OMR in Settings.
- **Arabic and English:** switch at any time. Amounts can be hidden with one tap; on Android they stay hidden until you show them again.

Bank messages are recognised from Bank Muscat, Sohar International, National Bank of Oman (NBO) and Bank Dhofar.

## Download

| Phone | Requires | Status | File |
|---|---|---|---|
| **Android** | Android 7.0 or later | Released | [Baisa-3.0.0-Android.apk](https://github.com/Fake11Code/BaisaMobileApp/releases/download/v3.0.0/Baisa-3.0.0-Android.apk) |
| **iPhone** | iOS 13 or later; automatic payments need iOS 17 or later | Preview | [Baisa-1.1.0-iPhone.ipa](https://github.com/Fake11Code/BaisaMobileApp/releases/download/v1.1.0/Baisa-1.1.0-iPhone.ipa) |

Once installed, Baisa downloads later updates in a smaller file made for your phone.

Release notes and checksums are on the [Releases page](https://github.com/Fake11Code/BaisaMobileApp/releases). Download Baisa only from this repository.

## Install on Android

1. On your phone, download the **APK** file above and open it.
2. If Android asks, allow your browser to install apps, then go back and tap **Install**.
3. Open **Baisa**.

**If Google Play Protect stops the installation:** this can happen because Baisa is installed from outside Google Play and can read SMS. If you see **More details**, tap it, then **Install anyway**. If that option does not appear, your phone does not allow this installation.

### Turn on automatic payments

1. On the Home screen, find **Add payments automatically** and tap **Turn on**. You can also use **Settings → Read bank messages**.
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
2. On Android, choose **Continue with Google** to use cloud backup, or **Use without an account**. If your account already has a copy, it is restored and the setup ends here.
3. Choose your salary day.
4. Enter an account name and its current balance.
5. On the Home screen, add a budget for each category you want to watch.
6. If you have more than one account, open **Settings → Accounts**, add them and choose the bank for each one.

## Cloud backup

Available on Android from version 2.1.0. It is off until you sign in with Google, on the welcome page or in **Settings → Cloud backup**.

- It saves your accounts, budgets, bills, jamiya, debts and the last 12 months of transactions. Older transactions stay on your phone only.
- To move to a new phone, install Baisa and sign in with the same Google account.
- Use one phone at a time. If another phone has saved to the same account, Baisa asks which data to keep.
- To delete the copy, open **Settings → Cloud backup → Delete cloud data and account**. Deleting the app does not delete the copy.

> [!WARNING]
> Without cloud backup, deleting the app or losing the phone erases your data. The iPhone version does not have cloud backup yet.

## Privacy

- **You choose whether to use the cloud.** Without signing in, your financial data stays on your phone.
- **The text of bank messages is never uploaded.** With cloud backup, the amount, shop name and date of each payment are saved as part of your transactions.
- **You choose how long message text is kept (Android).** Baisa can delete its copy right away, after a week, after a month, or never. Messages in your phone's own messaging app are not changed.
- **The developer could technically access cloud data.** The copy is stored with Google Firebase. Other users cannot open it, but it is not end-to-end encrypted.
- **No advertising or tracking.** On Android, Baisa contacts GitHub to look for new versions and sends none of your data with that request.
- **SMS access is optional.** Everything else works without it.

Read the full [privacy policy](PRIVACY.md).

## Known limitations

- Banks do not publish the wording of their messages and may change it, so some payments may be missed or misread. Compare your balance with your bank from time to time.
- Baisa is a tracking tool. It does not connect to your bank and cannot move money. Savings are recorded in Baisa only, so move the money in your bank app yourself.

## Updating

**Android 2.3.3 or later:** when a new version is available, a card appears on the Home screen. Tap **Update**. Baisa installs the new version and closes for a moment. The first time, Android asks you to turn on **Allow from this source**. You can also use the version row at the bottom of **Settings**.

**Android 2.1.0 to 2.3.2:** tap **Download** on the card, open the file and tap **Update**.

**Android 1.1.0 and iPhone:** download the new file from this page and install it over the existing app.

Your data stays. If the phone refuses the update, do not uninstall Baisa; [report the problem](https://github.com/Fake11Code/BaisaMobileApp/issues) first.

## Support

[Open an issue](https://github.com/Fake11Code/BaisaMobileApp/issues) with your phone model, system version and what happened.

Issues are public. If you include a bank message, first remove names, card and account numbers, and balances.

---

<sub>Baisa is independent and is not affiliated with or endorsed by any bank. Bank names belong to their owners.</sub>
