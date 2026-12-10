# Getting Started

After installing Nepal Compliance, open the **Nepal Compliance** workspace. The setup checklist at the top has five steps, the setup that tax, IRD reports and payroll need. A step ticks itself once the work is actually done, and it cannot be ticked before that. You can **Skip** a step that does not apply to you, or **Dismiss** the checklist for a day. Progress is shared by everyone on the site.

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
4. In the same row pick **Default Sales Tax Template** and **Default Purchase Tax Template**, usually **Nepal VAT 13% (Sales)** and **Nepal VAT 13% (Purchase)**, then **Save**.

The step ticks once every company has both accounts set.

The defaults fill the tax table on new Sales and Purchase Invoices as soon as the company is set. Without them those invoices start with no taxes. Each company has one default per side, so choosing one here clears the default flag on its other templates. A disabled template cannot be the default. A matching ERPNext **Tax Rule** still takes over once the customer or supplier is picked. See ERPNext's [Purchase Taxes and Charges Template](https://docs.frappe.io/erpnext/purchase-taxes-and-charges-template) guide for the template fields.

## First sales invoice

Create and submit a **Sales Invoice**. On submit it gets its BS date, the VAT split and the QR code. Its PDF is attached too if **Attach Invoice PDF on Submit** is ticked for the company under **Printing → Print Format by Company**.

The step ticks once any Sales Invoice is submitted.

## Salary structure

Leave types, salary components and income tax slabs for Nepal are created when the app is installed. See [HR and Payroll Compliance](HR-and-Payroll-Compliance) for how they work.

1. Create a **Salary Structure** from the Nepal salary components and submit it.
2. Assign it to employees with a **Salary Structure Assignment**.

The step ticks once a Salary Structure is submitted. Skip it if you do not run payroll in ERPNext.

# After setup

These are not on the checklist, but most sites need some of them.

## Customer and supplier PAN

Enter the PAN in **Tax ID** on each **Customer** and **Supplier**. It fills the IRD sales and purchase registers and feeds the Party Tax ID check.

## Invoice print format

1. Open **Nepal Compliance Settings** → **Printing** tab.
2. Choose the **Sales Invoice Print Format**. Use **Print Format by Company** if companies print differently.
3. Under **Invoice Stamp & Signature**, choose per print format whether submitted invoices carry the company stamp and the signature.

## IRD CBMS

Only businesses that must send invoices to IRD in real time need this. Open **CBMS Settings**, tick **Send Invoices to IRD CBMS** and enter your IRD credentials. See [CBMS Settings](Nepal-Compliance-Settings#2-cbms-settings).

## IRD registers

**Sales Register IRD** and **Purchase Register IRD** list invoices in the format IRD asks for and flag problems found by the IRD checks (see [IRD Checks](Nepal-Compliance-Settings#ird-checks-tab)).

## Holidays, employees and payroll

1. Add your public holidays in a **Holiday List** and set it as the company default.
2. Create each **Employee** with their PAN and, if enrolled, their SSF details.
3. Run a **Payroll Entry** for a BS month: **Get Employees**, **Create Salary Slips**, review, then submit. Income tax and SSF are worked out on each slip.
