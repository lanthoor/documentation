+++
title = "Features"
slug = "features"
weight = 2
prev = "/spendly/about/"
next = "/spendly/changelog/"
aliases = ["/spendly/features/analytics-and-insights/", "/spendly/features/budget-management/", "/spendly/features/categories-and-tags/", "/spendly/features/data-management/", "/spendly/features/expense-management/", "/spendly/features/income-tracking/", "/spendly/features/security/", "/spendly/features/user-interface/"]
+++

Spendly is made to be quick: tap the add button, enter an amount, pick a category and save.

## What you can do

- Record expenses and income, with a category, account, date, note and receipts
- Repeat entries daily, weekly or monthly
- Search and filter your transactions
- Set a monthly budget for all spending or for one category
- Compare months, calendar years and financial years
- Back up to a file and restore from it
- Lock the app with your fingerprint or PIN
- Choose a system, light or dark theme, and use large text or TalkBack

Spendly works with INR only, is in English and needs Android 8.0 or newer.

## A look at Spendly

{{< gallery >}}
{{< screenshot src="images/spendly/features/dashboard.png" caption="Home dashboard" alt="Dashboard for December 2026. A card shows a balance of ₹41,990, 45% kept, with a hare for expenses of ₹50,569 and a tortoise further ahead for income of ₹92,559. Below, Budgets shows ₹9,431 left of all spending, then Groceries, Travel and Food, followed by recent transactions. A bar at the bottom has Dashboard, Transactions, Analytics and Settings, with a separate add button." >}}
{{< screenshot src="images/spendly/features/add-expense.png" caption="Add expense form" alt="Add expense form with Spent selected and an amount of ₹400, above the line ₹2,820 left in Food before this. In a grid of categories, Food is selected. Below are buttons for the date (Today), the account (My Account) and a receipt, a note reading Lunch with Friends, a number keypad and a Save ₹400 button." >}}
{{< screenshot src="images/spendly/features/analytics.png" caption="Analytics for a month" alt="Analytics screen with Month selected. The headline says ₹1,560 less than you’d spent by this time last month. A line chart shows the running total for December staying below November’s and under a ₹60,000 budget line, with a Show as a list button. Below, Where it went compares categories with 1 to 29 November: Rent ₹18,000, same; Groceries ₹7,030, ₹2,920 more; Investments ₹6,000, same; Food ₹5,180, ₹2,020 more; Travel ₹4,330, ₹7,650 less; Shopping ₹2,890, ₹1,010 less." >}}
{{< /gallery >}}

{{< recording src="images/spendly/features/tour.mp4" caption="A short tour (13 seconds, no sound)" label="Screen recording of a short tour of Spendly. The steps are listed below." >}}

What the recording shows:

1. On the Dashboard, the add button is tapped.
2. A ₹230 Food expense is entered and saved.
3. **Analytics** is opened.
4. **Transactions** is opened, with the new expense at the top.

## Good to know

### Bank SMS

**Read bank SMS** is off until you turn it on in **Settings**, and needs SMS access. Spendly reads transaction messages from a list of bank, card and payment sender IDs, covering 40 banks and card issuers. Check each new transaction, then confirm it with **Looks right** or change it.

### Budget alerts

You get an alert at 75% and 100% of a limit. Budgets are checked when you save an expense, and in the background every few hours, so an alert for an expense added from a bank SMS may not arrive at once.

### Backup and restore

Both are under **Settings > Import and export**. **Restoring replaces the data on your phone.** The backup file includes your receipts and the text of the bank SMS that transactions came from, so keep it somewhere private.

On Android 9 and newer, Android can also include Spendly's data in your Google backup when that backup is encrypted with your screen lock, and in a transfer to a new phone.

### Deleting an account

Its transactions and recurring transactions move to an account you choose. The default account, `My Account`, can't be deleted.

### App lock and device check

While **App lock** is on, recent apps don't show your amounts. On Android 12 and older this also blocks screenshots.

Spendly uses Google Play Integrity to check the phone and the app when it starts. It may not run on rooted phones, custom ROMs or copies installed from outside the Play Store. It still opens when the check can't reach Google.
