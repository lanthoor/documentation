+++
title = "Features"
slug = "features"
weight = 1
prev = "/spendly/"
next = "/spendly/changelog/"
aliases = ["/spendly/about/", "/spendly/features/analytics-and-insights/", "/spendly/features/budget-management/", "/spendly/features/categories-and-tags/", "/spendly/features/data-management/", "/spendly/features/expense-management/", "/spendly/features/income-tracking/", "/spendly/features/security/", "/spendly/features/user-interface/"]
+++

Spendly is an alternative to money apps full of ads, subscriptions and cloud accounts. It is made to be quick: tap the add button, enter an amount, pick a category and save.

- **Offline first:** no account needed, and your records stay on your phone
- **Private:** no ads, and no server holds your financial data
- **Yours:** export to a file and restore from it

## What you can do

- Record expenses and income, with a category, account, date, note and receipts
- Add your own categories
- Link a refund to its expense
- Repeat entries daily, weekly or monthly
- Search your transactions, also by category or account, and filter them
- Set a monthly budget for all spending or for one category
- Compare months, calendar years and financial years, and look back at past months
- Back up to a file, with a password if you like, and restore from it
- Lock the app with your fingerprint or PIN
- Choose a system, light or dark theme, and use large text or TalkBack
- Use a layout made for tablets and foldables

Spendly works with INR only, is in English and needs Android 8.0 or newer.

## Trailer

{{< trailer src="images/spendly/features/trailer.mp4" poster="images/spendly/features/trailer.jpg" caption="The Spendly trailer (32 seconds, with music)" label="Spendly trailer, with music and no speech. The words and scenes are described below." >}}

What the trailer shows, in a widescreen cinema style with music and no speech:

1. The words "Every rupee has a story", then the name Spendly and "keep yours on your own phone".
2. A phone showing the Dashboard, with "Watch the race. Income against spending, at a glance."
3. An expense being entered, with "Spent it? Log it."
4. The Analytics screen, with "Know where it went."
5. Three phones showing Transactions, an expense from a bank SMS and Budgets, with "Bank SMS becomes an entry. You approve it."
6. "Offline first. No ads. No account. For Android."

## A look at Spendly

{{< gallery >}}
{{< screenshot src="images/spendly/features/dashboard.png" dark="images/spendly/features/dashboard-dark.png" caption="Home dashboard" alt="Dashboard for December 2026. A card shows a balance of ₹41,990, 45% kept, with a hare for expenses of ₹50,569 and a tortoise further ahead for income of ₹92,559. Below, Budgets shows ₹9,431 left of all spending, marked Getting low, then Groceries, Travel and Food, followed by recent transactions. A bar at the bottom has Dashboard, Transactions, Analytics and Settings, with a separate add button." >}}
{{< screenshot src="images/spendly/features/add-expense.png" dark="images/spendly/features/add-expense-dark.png" caption="Add expense form" alt="Add expense form with Spent selected and an amount of ₹400, above the line ₹2,820 left in Food before this. In a grid of categories, Food is selected. Below are buttons for the date (Today), the account (My Account) and a receipt, a note reading Lunch with Friends, a number keypad and a Save ₹400 button." >}}
{{< screenshot src="images/spendly/features/analytics.png" dark="images/spendly/features/analytics-dark.png" caption="Analytics for a month" alt="Analytics screen with Month selected. The headline says ₹1,560 less than you’d spent by this time last month. A line chart shows the running total for December staying below November’s and under a ₹60,000 budget line, with a Show as a list button. Below, Where it went compares categories with 1 to 30 November: Rent ₹18,000, same; Groceries ₹7,030, ₹2,920 more; Investments ₹6,000, same; Food ₹5,180, ₹2,020 more." >}}
{{< screenshot src="images/spendly/features/transactions.png" dark="images/spendly/features/transactions-dark.png" caption="Transactions" alt="Transactions screen with a search box and the filters All, Spent, Received and Category. Entries are grouped by day with a total for each, for example Monday 28 December: Masala dosa and coffee ₹180 and Auto to office ₹120." >}}
{{< screenshot src="images/spendly/features/budgets.png" dark="images/spendly/features/budgets-dark.png" caption="Budgets" alt="Budgets screen. A card says ₹9,431 left of all spending in December, 84% used and marked Getting low. Below, each category has a progress bar: Groceries ₹970 left, Travel ₹670 left, Food ₹2,820 left, Shopping ₹2,110 left and Media ₹860 left." >}}
{{< screenshot src="images/spendly/features/bank-sms.png" dark="images/spendly/features/bank-sms-dark.png" caption="An expense from a bank SMS" alt="Transactions screen with a card headed New from SMS: HDFC Debit Transaction, ₹450, with the buttons Looks right, Change and Skip. The same expense is listed under Today." >}}
{{< /gallery >}}

### Tour

{{< recording src="images/spendly/features/tour.mp4" dark="images/spendly/features/tour-dark.mp4" caption="A tour (30 seconds, no sound)" label="Screen recording of a tour of Spendly, with each touch shown as a dot. The steps are listed below." >}}

What the recording shows, with a dot wherever the screen is touched:

1. On the Dashboard, the top card is swiped from the month to the calendar year and the financial year, then back.
2. The add button is tapped, and a ₹230 Food expense is entered and saved.
3. **Analytics** is opened and scrolled down to where the money went, category by category.
4. Back on the Dashboard, **See all** opens Budgets.

## Good to know

### Bank SMS

**Read bank SMS** is off until you turn it on in **Settings**, and needs SMS access. Spendly reads transaction messages from a list of bank, card and payment sender IDs, covering 40 banks and card issuers. Check each new transaction, then confirm it with **Looks right** or change it.

### Categories

Add your own under **Settings > Categories**, and rename or delete them there. The built-in ones can't be changed. Deleting a category moves its transactions and recurring transactions to **Others**. If it has a budget, you choose whether to delete the budget or add it to the Others budget.

### Refunds

When you record money received as a **Refund**, **Refund for** links it to the expense it came from. A linked refund lowers what you spent in that expense's category, budget and month, and doesn't count as income. Anything refunded beyond the expense still counts as income.

### Budget alerts

You get an alert at 75% and 100% of a limit. Budgets are checked when you save an expense, and in the background every few hours, so an alert for an expense added from a bank SMS may not arrive at once.

### Backup and restore

Both are under **Settings > Import and export**. **Restoring replaces the data on your phone.** The backup file includes your receipts and the text of the bank SMS that transactions came from. You can give it a password when you export it. **A forgotten password can't be recovered**, and versions before 1.4.0 can't restore such a file. Without a password, keep the file somewhere private. A restore leaves out any receipt whose file is missing, damaged or not a picture or PDF, and tells you how many.

On Android 9 and newer, Android can also include Spendly's data in your Google backup when that backup is encrypted with your screen lock, and in a transfer to a new phone.

### Deleting an account

Its transactions and recurring transactions move to an account you choose. The default account, `My Account`, can't be deleted.

### App lock and device check

While **App lock** is on, recent apps don't show your amounts. On Android 12 and older this also blocks screenshots.

Spendly uses Google Play Integrity to check the phone and the app when it starts. It may not run on rooted phones, custom ROMs or copies installed from outside the Play Store. It still opens when the check can't reach Google.
