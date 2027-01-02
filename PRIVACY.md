# Privacy policy

[العربية](PRIVACY.ar.md) · [Back to Baisa](README.md)

This policy applies to Baisa 2.1.0 and later for Android and Baisa 1.1.0 for iPhone. The iPhone version has no cloud backup and does not look for updates, so only the first two sections below apply to it.

## Data on your phone

Baisa stores the accounts, balances, transactions, budgets, bills, jamiya and debts that you enter, and the payments it reads from bank messages. Unless you turn on cloud backup, Baisa does not send this data anywhere. Deleting the app erases it from the phone.

## Bank messages

Reading messages is optional. On Android it needs the SMS permission, which you can remove at any time in the phone's settings. On iPhone you choose which messages the Shortcuts app passes to Baisa. Messages are read on the phone, and their text is never uploaded.

Baisa keeps a copy of the text with the payment on your phone. On Android, from version 3.0.0, you can choose in **Settings → How Baisa behaves** to delete this copy right away, after a week, after a month, or never. A payment that is waiting for you to confirm it keeps its message until you do. Messages in your phone's own messaging app are not changed.

## Cloud backup (Android, optional)

Cloud backup starts only when you sign in with Google. It uses Firebase, a Google service.

**What is saved**

- Your accounts: the names, banks and balances you entered
- Your budgets, bills, jamiya and debts, including their names and payments
- Transactions from this month and the 12 months before it: amount, type, category, name or shop, date, and whether it came from a message. Older payments are kept only if they belong to a bill, jamiya or debt.
- The category you chose for each shop, your salary day, your language and your other choices in Settings, such as limits and automatic actions
- What was left over from your budget in a month, and what you did with it
- Details of your Google account that Firebase keeps for sign-in, such as your name, email address and profile picture

**What is not saved:** the text of bank messages.

**Who can access it**

- You, with your Google account. Other Baisa users cannot open your data.
- The developer of Baisa, who manages the Firebase project and could technically access the data. It is not end-to-end encrypted.
- Google, which stores the data as the service provider. The servers may be outside Oman. See [Privacy and Security in Firebase](https://firebase.google.com/support/privacy).

Your data is used only to provide the backup. It is not sold or used for advertising.

**How long it is kept**

Months older than the last 12 are removed from the copy the next time Baisa saves. The rest stays until you delete it. Signing out or deleting the app does not delete the copy.

**How to delete it**

In Baisa, open **Settings → Cloud backup → Delete cloud data and account**. This deletes the copy and your Baisa sign-in account. It does not affect your Google account or the data on your phone. Google may need some time to remove deleted data from its own backups.

## Checking for updates (Android)

When it opens, and about once a day while in use, Baisa asks GitHub for the latest version number. The request contains none of your financial data or your Google account. As with any website, GitHub receives your IP address.

## Advertising and tracking

Baisa has no advertising and no usage tracking.

## Changes and questions

Changes to this policy are published on this page. For questions, [open an issue](https://github.com/Fake11Code/BaisaMobileApp/issues). Issues are public, so do not include personal or financial details.
