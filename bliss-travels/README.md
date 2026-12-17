# Bliss Tours & Travels – Daybook

A single-page web app for the agency's daily register, built from the
*Bliss Tours & Travels requirement* sheet. Open `index.html` in any browser
(or publish it with GitHub Pages: it is served at `/bliss-travels/`).

## What it records

Every column of the requirement sheet, in the same order:

| Section | Fields |
|---|---|
| Booking | Date · Service · PNR · Pax name · No. pax · Sector · Date of travel · Ticket number · Airline |
| Amounts | Net to pay · supplier for Net to pay · Net from customer · **Margin** |
| Receipt from customer | Date of receipt · Mode of receipt · Reference |
| Payment made | Payment amount · To whom the payment was made · Mode of payment · Details of payment |

Drop-down menus, as asked in the sheet's notes:

- **Service**: Airline ticket, Rail, Others (Others asks for a name, e.g. *Visa service*).
- **Net to pay supplier**: Supplier 1, Supplier 2, Supplier 3, Others.
- **Mode of receipt / Mode of payment**: Cash, GP (Google Pay), Account transfer.
- **To whom the payment was made**: Supplier 1–3, expenses (Electricity,
  Internet), Others.
- **Margin** = Net from customer − Net to pay, worked out automatically
  (shown red when negative).

Supplier names, expense heads and services can be changed in **Settings**
(one per line).

An entry can be a booking, a payment (e.g. the electricity bill), or both.

## Reports

- Totals: bookings and pax, net from customers, net to pay, margin and margin %,
  amounts awaiting receipt, payments made and the balance due to suppliers.
- **Supplier & cash balances** tab: each supplier's net to pay vs. paid,
  expenses by head, money in/out by Cash / GP / Account transfer, and the list
  of bookings whose customer payment has not been received yet.
- Filters by date range, service, or “only with a payment”, and a search box
  (PNR, name, ticket, sector, supplier…). Totals follow the filters.

## Saving, export and backup

- Entries are saved in the browser on the device in use (localStorage).
- **Export CSV** downloads the shown entries with the sheet's column headings
  (opens in Excel). **Copy CSV** copies them to paste straight into Excel or
  Google Sheets.
- **Backup** downloads a `.json` file of all entries and lists; **Restore**
  loads one, e.g. to move to another computer. Take a backup regularly:
  clearing the browser's data removes the entries.
- The app opens with a few sample entries; **Clear sample entries** removes them.
