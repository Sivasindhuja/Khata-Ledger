# Khata Ledger

**A simple, offline-first digital ledger for small shops.**

Khata Ledger helps shop owners manage customer dues and payments without maintaining a paper notebook. It is designed to be simple enough for anyone to use, even without technical knowledge.

## Why Khata Ledger?

Many small shops still record customer credit and payments in notebooks. This works, but finding old entries, calculating balances, and remembering pending payments can become difficult.

Khata Ledger brings these everyday tasks into one simple application. The focus is not on adding unnecessary features, but on making daily record-keeping easier, faster, and more reliable.

## Features

- **Customer Management** – Add and manage customers with their name, phone number, and room details.
- **Quick Search** – Find customers using their name, room number, or phone number.
- **Digital Khata** – Maintain a separate transaction history for every customer.
- **GAVE & GOT Entries** – Record credit given to customers and payments received.
- **Automatic Balance Calculation** – View the amount a customer owes or has paid.
- **Payment Tracking** – Track older pending amounts and allocate payments to the oldest dues first.
- **Overdue Reminders** – Identify credit entries that have remained unpaid for more than seven days.
- **Call & WhatsApp** – Contact customers directly and prepare a WhatsApp reminder with their outstanding balance.
- **Transaction History** – Keep a record of entries, including voided transactions.
- **Data Backup & Restore** – Export records as JSON and import them when needed.
- **Duplicate Warnings** – Get alerts when similar customer details are entered.
- **Offline Support** – Continue using the app even when an internet connection is unavailable after the app has been loaded.

## Design Approach

The application is built around one main idea: **the shopkeeper should not have to think about how to use the app.**

- Simple screens with clear actions.
- Large, easy-to-understand buttons.
- Minimal steps to record a transaction.
- High-contrast colours for better visibility.
- No unnecessary dashboards or complicated settings.

The interface uses a yellow and charcoal colour combination, with a clean layout designed primarily for mobile devices.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML | Application structure |
| CSS | Styling and responsive layout |
| JavaScript | Application logic and interactions |
| IndexedDB | Primary browser-based data storage |
| LocalStorage | Fallback and migration support |
| Service Worker | Offline application support |
| Web App Manifest | Installable PWA configuration |
| GitHub Pages | Static hosting |

## Data Storage & Privacy

Khata Ledger stores customer and transaction records in the browser on the device where the application is used.

- Customer records are not uploaded to GitHub.
- No backend server or database account is required.
- Data remains available after refreshing or reopening the application, provided browser storage is preserved.
- JSON export and import allow the shopkeeper to back up and restore records.

**Important:** Browser data is specific to the device and website origin. Clearing browser data, resetting the device, or uninstalling the browser may result in data loss. Regular backups are strongly recommended.

The application does not automatically synchronise records between devices.

## Getting Started

### Use the Hosted Application

Open the GitHub Pages link:

https://sivasindhuja.github.io/Khata-Ledger/

The application can be installed on a supported mobile browser using its **Add to Home Screen** or **Install** option.

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Sivasindhuja/Khata-Ledger.git
   ## Important Notes
## Important Notes

- Keep a backup of your records regularly.
- Export existing records before changing devices or moving to a different browser origin.
- When moving from the downloaded HTML version to the hosted application, export the old records first and import them into the new application.
- WhatsApp reminders are prepared for manual review and sending. Messages are never sent automatically.

## Project Goal

Khata Ledger is built to solve a small but real problem: making everyday credit and payment tracking easier for small shop owners.

The goal is simple — **less paperwork, easier tracking, and fewer missed payments.**

## Repository

GitHub: https://github.com/Sivasindhuja/Khata-Ledger

---

*Built with a focus on simplicity, practical use, and reliable everyday record-keeping.*
