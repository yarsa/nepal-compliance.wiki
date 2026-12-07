# Getting Started

After installing Nepal Compliance, open the **Nepal Compliance** workspace. The setup checklist at the top walks through each step below. A step ticks itself once the work is actually done, and it cannot be ticked before that. Progress is shared by everyone on the site.

The checklist is visible to System Managers, Accounts Managers/Users and HR Managers/Users. Dismiss it from the workspace once you no longer need it.

# Accounting

## BS fiscal year

IRD reports and income tax slabs follow the Nepali fiscal year, which runs from Shrawan 1 to the end of Ashadh.

1. Go to **Fiscal Year** and create a new one.
2. Pick the start date in BS (Shrawan 1). The end date fills in.
3. Make sure the year covers today.

The step ticks once a fiscal year starting on Shrawan 1 covers today. A site set up in BS from the setup wizard already has one.

## Company PAN and stamp

Your PAN prints on every invoice and appears in every IRD report.

1. Open each **Company**.
2. Enter the PAN in **Tax ID**.
3. Optionally upload the **Company Stamp** so submitted invoices can carry it (see [Invoice print format](#invoice-print-format)).

The step ticks once every company has a Tax ID.

## VAT accounts and tax templates

IRD reports take VAT only from the accounts you configure. A company without a row shows VAT as 0.

1. Open **Nepal Compliance Settings** → **Tax** tab.
2. In **VAT Accounts** add one row per company with its sales and purchase VAT account.
3. Click **Tools → Create Tax Templates** to create the VAT sales and purchase tax templates.

The step ticks once every company has both accounts set.

## Customer and supplier PAN

Customer and supplier PANs fill the IRD sales and purchase registers and feed the Party Tax ID check.

1. Open a **Customer** (or Supplier).
2. Enter the PAN in **Tax ID** and save.

The step ticks once any customer has a Tax ID.

## Invoice print format

1. Open **Nepal Compliance Settings** → **Printing** tab.
2. Choose the **Sales Invoice Print Format**. Use **Print Format by Company** if companies print differently.
3. Under **Invoice Stamp & Signature**, choose per print format whether submitted invoices carry the company stamp and the signature.

The step ticks once a Sales Invoice print format is chosen.

## IRD CBMS (optional)

Only businesses that must send invoices to IRD in real time need this. Everyone else can press **Skip**.

1. Open **CBMS Settings**.
2. Tick **Configure CBMS** and enter your IRD username, password and PAN/VAT.
3. Save. Submitted sales invoices and returns are then posted to CBMS, and **Sync Failed Invoice** retries any that failed.

See [CBMS Settings](Nepal-Compliance-Settings#2-cbms-settings) for details.

## First sales invoice

Create and submit a **Sales Invoice**. On submit it gets its BS date, the VAT split and the QR code, and its PDF is attached.

The step ticks once any Sales Invoice is submitted.

## Sales register (IRD)

Open **Sales Register IRD** from the workspace. It lists invoices in the format IRD asks for and flags problems found by the IRD checks (see [IRD Checks](Nepal-Compliance-Settings#ird-checks-tab)). The Purchase Register IRD works the same way.

# HR and Payroll

Leave types, salary components and income tax slabs for Nepal are created when the app is installed. See [HR and Payroll Compliance](HR-and-Payroll-Compliance) for how they work.

## Holiday list

Add the public holidays your company observes in a **Holiday List**, then set it as the company's default. Leave and payroll use it to count working days.

The step ticks once a Holiday List exists.

## Employee

Create an **Employee** with their PAN and, if they are enrolled, their SSF details.

The step ticks once there is an active employee.

## Salary structure

1. Create a **Salary Structure** from the Nepal salary components and submit it.
2. Assign it to employees with a **Salary Structure Assignment**.

The step ticks once a Salary Structure is submitted.

## First payroll

1. Create a **Payroll Entry** for a BS month.
2. Click **Get Employees**, then **Create Salary Slips**.
3. Review the slips and submit. Income tax and SSF are worked out on each slip.

The step ticks once a Payroll Entry is submitted.
