# CCQ Construction Payroll with Sage 50 — Rénovations Brindelac inc.

A complete, free training course in **Québec construction payroll (CCQ) and bookkeeping with Sage 50 Premium Accounting (Canadian edition)**.
You are the new bookkeeper of *Rénovations Brindelac inc.*, a small residential renovation company in Drummondville, Québec.
You do the whole month of **June 2026**: supplier bills with GST and QST, four construction workers paid every week (journeyman, apprentice, labourer, painter), overtime, a rain week, the 24 June holiday, remittances to the CCQ, Revenu Québec and the Receiver General, a subcontractor, customer invoices, the bank reconciliation and the month-end reports.

Prepared by **Alireza Abbaspour Kanzagh**.

> All companies, people, addresses and numbers (NEQ, RBQ, BN, QST, CCQ, CNESST, bank) are fictional. No real Social Insurance Numbers are used.
> Every rule and rate in the book is shown with a picture of its official source page (CCQ, Revenu Québec, CRA, RBQ, CNESST).

---

## What is in this repository

| Folder | What it is | When you use it |
|---|---|---|
| [`book/`](book/) | **The book** (PDF, 174 pages, in 5 files) | Read it step by step. Every document, every Sage screen, every journal entry. |
| [`source-documents/`](source-documents/) | **The source documents of June** (PDF, 75 documents) | Bills, time sheets, pay stubs, cheques, notices: the papers that come to your desk. |
| [`sage-data/`](sage-data/) | **Sage backup files** (`.CAB`) | Restore them in Sage: the start file and two checkpoints. |

### The book (5 files)

1. [Book Part 1 - The company and the rules (pages 1-40)](book/) — the company, how the training was built, and the CCQ payroll rules: rates, the 13 %, pension, MÉDIC, union dues, QPP/EI/QPIP, overtime, rain days, holidays, subcontractors.
2. [Book Part 2 - June 1 to 4 (pages 41-74)](book/) — restore the file, rent, supplier bills by job site, the first June payroll.
3. [Book Part 3 - June 5 to 11 (pages 75-100)](book/) — the Friday payment runs, an Interac e-transfer, the week of rain and the second payroll.
4. [Book Part 4 - June 18 to 30 (pages 101-151)](book/) — overtime and meal allowance, an apprentice raise, the CCQ / Revenu Québec / PD7A remittances, a loan, invoices, a subcontractor, deposits.
5. [Book Part 5 - Close June, appendix (pages 152-174)](book/) — bank reconciliation, trial balance, payroll reports, job profit, aging, backup.

### The Sage data

| File | What it contains |
|---|---|
| `0 - START - Brindelac-Start-2026-05-30.CAB` | **Start here.** The company on May 29, 2026 (March to May already entered). The book calls it `Brindelac-Start-2026-05-30.CAB`. |
| `1 - June entered (end of Part 2).CAB` | Checkpoint: every June document entered (end of book Part 2). |
| `2 - FINISHED - June closed (end of Part 3).CAB` | The finished month: bank reconciled, reports done. Compare your work with this file. |

If you get stuck, restore the checkpoint before your problem and go on from there.

---

## How to start

1. Install **Sage 50 Premium Accounting** (Canadian edition, Release 2025 or newer; the book uses Release 2025, Student version).
2. Download `sage-data/0 - START - Brindelac-Start-2026-05-30.CAB`.
3. In Sage: **File > Restore from Backup**, choose the `.CAB` file, and save the company in a new folder.
4. Read **Book Part 1** first (the rules), then follow Part 2 page by page with the source documents.
5. At the end, check your numbers with the trial balance in book section 3.2, or restore the finished file and compare.

> Payroll taxes are calculated by **your** Sage, with its own tax tables. Read book section 0.2 first: it explains why your numbers can be a little different from the book, and how to fix it with one journal entry.

## Video lessons

The course has **58 English video lessons** (A1-A2 English, step by step, with subtitles). One video for every topic of the book.
The YouTube links will be added here.

**Part 0 · Meet the company**

| Lesson | Book section | Topic |
|---|---|---|
| 1 | 0.2 | Why Don't My Sage Payroll Numbers Match the Government Rates? |
| 2 | 0.3 | Payroll Deduction Difference? Fix It with One Journal Entry |
| 3 | 0.1 | Meet a Real Québec Renovation Company (Before You Do Its Books) |

**Part 1 · The world of Québec construction payroll (rules, with the official pages)**

| Lesson | Book section | Topic |
|---|---|---|
| 4 | 1.1 | What Is the CCQ? Québec Construction Commission Explained from Zero |
| 5 | 1.2 | Residential vs Commercial Construction in Québec: Why Your Pay Rate Changes |
| 6 | 1.3 | What Is a Journeyman? Journeyman vs Apprentice vs Labourer |
| 7 | 1.4 | How an Apprentice Carpenter Gets a Raise in Québec (the 4,000-Hour Rule) |
| 8 | 1.5 | How to Find Official CCQ Wage Rates (CCQ Rate Tool, Step by Step) |
| 9 | 1.6 | The CCQ 13%: Vacation Pay Explained (Why It's Not on the Cheque) |
| 10 | 1.7 | CCQ Vacation and Holiday Dates 2026: How Construction Holidays Work |
| 11 | 1.8 | CCQ Pension and MÉDIC Insurance on a Pay Stub, Explained |
| 12 | 1.9 | Construction Union Dues in Québec: How Much and How They Are Calculated |
| 13 | 1.10 | The CCQ Levy and Other Employer Contributions (AECQ, Training Fund) |
| 14 | 1.11 | Taxable Benefit on a Québec Pay Stub: Money You Never Get but Pay Tax On |
| 15 | 1.12 | Safety Equipment Indemnity: The Non-Taxable Line on a CCQ Pay |
| 16 | 1.13 | What Is QPIP on My Pay Stub? (and QPP, EI) |
| 17 | 1.13 | Federal Tax vs Québec Tax: Why Québec Workers See Two Income Taxes |
| 18 | 1.14 | The Real Cost of an Employee in Québec (FSS, CNESST, Employer QPP) |
| 19 | 1.14 | What Is the FSS in Québec? Health Services Fund in Plain English |
| 20 | 1.14 | CNESST Rate for Construction: How to Find Your Unit and Rate |
| 21 | 1.15 | How to Read a Québec Construction Pay Stub, Line by Line |
| 22 | 1.15 | Gross Pay to Net Pay: Calculate a Real Construction Pay by Hand |
| 23 | 1.16 | Overtime Rules in Québec Construction: Time and a Half Explained |
| 24 | 1.16 | Overtime Meal Allowance: Is It Taxable in Canada? |
| 25 | 1.17 | Rain Day in Construction: When Does the Worker Get Paid? |
| 26 | 1.18 | CCQ Working Hours: Can You Make Up a Rain Day on Saturday? |
| 27 | 1.19 | June 24 Holiday in Québec: What Changes for Payroll |
| 28 | 1.20 | Subcontractor vs Employee in Québec Construction |
| 29 | 1.20 | How to Check an RBQ Licence Before You Pay a Contractor |
| 30 | 1.20 | T5018 Explained: Reporting Payments to Subcontractors |
| 31 | 1.20 | Revenu Québec Attestation: The 25,000 $ Rule for Contractors |

**Part 2 · June in Sage, document by document**

| Lesson | Book section | Topic |
|---|---|---|
| 32 | 2.1 | Restore a Sage 50 Backup and Start a New Month |
| 33 | 2.2 | Post-Dated Cheque: How to Record It (Rent Example) |
| 34 | 2.3 | GST and QST on a Supplier Bill: Enter a Québec Purchase Invoice |
| 35 | 2.3 | Charging Costs to a Job: Projects in Sage 50 |
| 36 | 2.4 | Enter a Weekly Construction Payroll in Sage 50 (Paycheques Journal) |
| 37 | 2.4 | Construction Time Sheet: From Paper to Payroll |
| 38 | 2.4 | Pay by Cheque or Direct Deposit? How Payroll Payment Works in Canada |
| 39 | 2.5 | Paying Suppliers: Accounts Payable Payment Run on Friday |
| 40 | 2.6 | Interac e-Transfer from a Customer: How to Record It |
| 41 | 2.7 | Rain, Overtime and a Saturday: Reading a Messy Time Sheet |
| 42 | 2.8 | Overtime Pay Calculation in Sage 50: Time and a Half + Meal Allowance |
| 43 | 2.9 | Change an Employee's Pay Rate in Sage 50 (Apprentice Promotion) |
| 44 | 2.10 | CCQ Monthly Report: What It Is and How the Employer Pays It |
| 45 | 2.11 | Revenu Québec Source Deductions Remittance (Step by Step) |
| 46 | 2.12 | PD7A Explained: Paying Source Deductions to the Receiver General |
| 47 | 2.12 | Sage 50 Payroll Remittance Report: Find What You Owe |
| 48 | 2.13 | Truck Loan Payment: Split Principal and Interest |
| 49 | 2.14 | Final Invoice on a Construction Contract (Progress Billing) |
| 50 | 2.15 | Entering a Subcontractor Bill and Tracking It for T5018 in Sage 50 |
| 51 | 2.16 | Customer Cheque and Bank Deposit |
| 52 | 2.17 | Time and Materials Invoice: Billing Labour + Materials to a Landlord |

**Part 3 · Close June**

| Lesson | Book section | Topic |
|---|---|---|
| 53 | 3.1 | Bank Reconciliation with Outstanding Cheques in Sage 50 |
| 54 | 3.2 | Trial Balance: Read It and Check It in 5 Minutes |
| 55 | 3.3 | Month-End Payroll Checklist for a Québec Construction Company |
| 56 | 3.4 | Is This Job Profitable? Project Report in Sage 50 |
| 57 | 3.5 | Accounts Receivable and Payable Aging at Month End |
| 58 | 3.6 | Back Up Sage 50 and Get Ready for Next Month |

---

## فارسی

یک دورهٔ کامل و رایگان **حقوق و دستمزد ساختمانی کِبِک (CCQ) و حسابداری با Sage 50** (نسخهٔ کانادا).
شما حسابدار تازهٔ شرکت *Rénovations Brindelac inc.* هستید، یک شرکت کوچک بازسازی ساختمان در Drummondville کِبِک. کل ماه **ژوئن ۲۰۲۶** را انجام می‌دهید: قبض‌های تأمین‌کننده با GST و QST، حقوق هفتگی چهار کارگر ساختمانی، اضافه‌کار، هفتهٔ بارانی، تعطیلی ۲۴ ژوئن، پرداخت به CCQ و Revenu Québec و دولت فدرال، پیمانکار فرعی، فاکتور مشتری، مغایرت‌گیری بانکی و گزارش‌های پایان ماه.

تهیه‌کننده: **Alireza Abbaspour Kanzagh**

- **پوشهٔ `book`:** کتاب (۱۷۴ صفحه، در پنج فایل). هر قانون با عکس صفحهٔ رسمی‌اش.
- **پوشهٔ `source-documents`:** ۷۵ سند ماه ژوئن (قبض، کارت ساعت، فیش حقوقی، چک، اطلاعیه).
- **پوشهٔ `sage-data`:** فایل‌های پشتیبان Sage: فایل شروع، فایل بعد از ورود همهٔ اسناد ژوئن، و فایل پایان ماه برای مقایسه.

**ویدیوها:** ۵۸ درس انگلیسی (زبان ساده، با زیرنویس). لینک‌های یوتیوب بعداً اینجا اضافه می‌شود.

**شروع کار:** فایل `0 - START` را دانلود کنید، در Sage با **File > Restore from Backup** باز کنید، بخش ۱ کتاب (قوانین) را بخوانید و بعد بخش ۲ را صفحه‌به‌صفحه با اسناد دنبال کنید.
