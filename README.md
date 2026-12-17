# Budget-Flow

A simple income and expense tracker that runs entirely in the browser. Add transactions, see your total income, total expense and balance update instantly, and keep your data between visits. Built with plain HTML, CSS and JavaScript, with no frameworks or build step.

The interface is in Turkish ("Harcama Takip Uygulaması") and amounts are in Turkish lira (TL).

## Features

- Add an income (`Gelir`) or expense (`Gider`) with a description and an amount
- Input validation: the description is required and the amount must be a positive number
- Summary cards for total income, total expense and balance
- Balance is shown in red when negative and in green otherwise
- Transaction list with the date of each entry (Turkish date format)
- Delete a transaction with one click
- Data is saved in the browser's `localStorage` and restored on page load

## Getting started

No installation is needed.

1. Clone or download the repository.
2. Open `index.html` in a web browser.

```bash
git clone https://github.com/canuakgun/Budget-Flow.git
cd Budget-Flow
# then open index.html in your browser
```

## Usage

1. Enter a description (e.g. `Market alışverişi`).
2. Enter the amount in TL.
3. Choose the type: **Gider** (expense) or **Gelir** (income).
4. Click **Ekle**. The entry appears in the list and the summary cards update.
5. Click ❌ next to an entry to delete it.

## Data storage

Transactions are stored as JSON in the browser's `localStorage` under the key `harcamalar`.

- Data stays on your device and is not sent anywhere.
- Data is tied to the browser and the page address. Clearing site data removes it.

Each transaction has this shape:

| Field | Description |
| ----- | ----------- |
| `id` | Unique ID created with `Date.now()`, used for deleting |
| `aciklama` | Description |
| `miktar` | Amount (number) |
| `tur` | `gelir` (income) or `gider` (expense) |
| `tarih` | Creation date |

## Code overview

| Part | Responsibility |
| ---- | -------------- |
| `Harcama` class | One transaction (description, amount, type, date, id) |
| `UygulamaYoneticisi` class | Holds the list and provides `harcamaEkle`, `harcamaSil`, `toplamGelirHesapla`, `toplamGiderHesapla` and `bakiyeHesapla` |
| `formuGonder()` | Reads and validates the form, adds the transaction |
| `listeGuncelle()` | Renders the transaction list |
| `ozetGuncelle()` | Updates the summary cards and the balance color |
| `kaydet()` / `yukle()` | Save to and load from `localStorage` |

## Project structure

```
Budget-Flow/
├── index.html    # Page structure (form, summary, list)
├── style.css     # Styling
└── script.js     # Application logic
```

## Tech stack

- HTML5
- CSS3
- JavaScript (ES6 classes, DOM API, `localStorage`)
