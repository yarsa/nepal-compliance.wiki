This document outlines the compliance requirements with credible sources.

## Compliance Requirements

- Nepal tax regulations require maintaining an **audit trail of all submitted invoices**. Deletion of submitted invoices is prohibited to ensure compliance.
- **Cancelled invoices** can still be printed and exported. A dedicated report called **Sales Cancellation Register** is available in the **Nepal Compliance workspace**.
- Invoice documents use a **custom naming function** that implements collision detection to ensure **unique invoice numbers**, even under high concurrent submission rates.  
  **Series Source:** `doc.naming_series` or the first option from the `naming_series` field.
- The **company logo** must be attached in the **Logo For Printing** field in the **Company Doctype** in order to appear in the default print formats provided by Nepal Compliance.
- **Purchase Invoices must include the supplier's original bill number** (`bill_no` field) before submission.  
  - If the field is empty, the system automatically:
    - Expands the collapsed section containing `bill_no`
    - Scrolls to the field
    - Focuses the cursor on it
- Each invoice is assigned a **unique QR code**, stored in the `qr_code` field.  
  The QR code typically encodes information such as:
  - Invoice number
  - Date
  - Total amount
  - VAT amount
  - Seller VAT number
  - Buyer VAT number
- Nepal Compliance provides **automatic and manual email sending** for **Sales Invoices** and **Purchase Invoices**, including:
  - Email validation
  - Content generation
  - PDF attachment
  - Asynchronous delivery

  **Note:**
  - Supplier email must be stored in **Supplier Email Address** field in the **Supplier Doctype**
  - Customer email must be stored in **Customer Email Address** field in the **Customer Doctype**
  - A **default outgoing email account must be configured**

---

## Nepal Compliance Reports

Nepal Compliance provides **ready-made downloadable reports**. All reports are available in a single public workspace called **Nepal Compliance**.

---

### 1. Sales and Sales Return VAT Register

These reports display **detailed VAT information for sales transactions**.

- **Sales VAT Register** → Shows regular sales.
- **Sales Return VAT Register** → Shows returned sales.

#### Report Details

Each report includes:

- Posting Date
- Customer Information
- Company
- Discount
- VAT
- TDS
- Total Taxes and Charges
- Total Advance
- Outstanding Amount (per individual invoice)

Totals are displayed in the **last row of the report**.

#### Key Notes

- All column values are calculated **per individual invoice**.
- Returns are recorded **per invoice**, not per line item.
- **Item-wise returns** are recorded in **Sales Return Register (IRD Format Reports)**.
- Return reports also track **the original invoice against which the return was made**.

---

### 2. Purchase and Purchase Return VAT Register

These reports display **detailed VAT information for purchase transactions**.

- **Purchase VAT Register** → Shows regular purchases.
- **Purchase Return VAT Register** → Shows returned purchases.

#### Report Details

Each report includes:

- Posting Date
- Supplier Information
- Company
- Discount
- VAT
- TDS
- Total Taxes and Charges
- Outstanding Amount per invoice

Totals are displayed in the **last row of the report**.

#### Key Notes

- All values are calculated **per individual invoice**.
- Returns are recorded **per invoice**, not per line item.
- **Item-wise returns** are recorded in **Purchase Return Register (IRD Format Reports)**.
- Return reports track **the original invoice against which the return occurred**.

---

### 3. Party-wise Sales and Purchase Register

These reports provide **item-level transaction data organized by party (customer or supplier)**.

They show:

- Each line item within an invoice
- Subtotals per invoice
- Overall grand totals
- Invoice status

#### Sales Register

Displays itemized **sales transactions grouped by customer**, including:

- Each item in the invoice
- Subtotals per invoice
- Overall totals across the selected date range

#### Purchase Register

Mirrors the Sales Register structure but for **supplier purchase transactions**, including:

- Itemized supplier purchases
- Invoice-level totals
- Overall totals

---

### 4. Monthly Sales and Purchase Register

These reports are designed **month-wise according to the Bikram Sambat (BS) calendar**.

Also known as the **Maske Bari Report**.

#### Features

- BS month-based purchase and sales summaries
- Post-query Nepali month filtering
- Export reports for a **specific fiscal year**
- Generate reports for **individual months**
- Filter by **specific supplier or customer**

---

### 5. Landing Cost Reports for Purchase

This report exposes **Landed Cost Voucher data**.

### Report Includes

- Voucher number
- Voucher type
- Charge distribution details
- Item-level breakdown

#### Item-Level Details

- Quantity
- Rate
- Applicable charges
- Distributed charges based on:
  - Quantity
  - Amount
  - Manual distribution
- Total taxes and charges
- Expense account

---

### 6. Materialized Reports

This report focuses on **Sales and Purchase Invoices** and provides enhanced tracking.

### Features

- VAT and TDS tax breakdown
- Print status tracking
- CBMS synchronization status

#### Detailed Fields

- Creation date
- Posting date
- Party type
- Party name
- Document status
- Created by
- Printed by

---

### 7. VAT Return Reports

This report calculates **net VAT liability**.

#### Calculation Logic

It compares:

- **VAT collected from sales**
- **VAT paid on purchases**

Then calculates the **difference (Net VAT)**.

#### Features

- Filter by:
  - Customer
  - Supplier
  - All Parties
- Custom **date range filtering**
- Final aggregated totals including:
  - Total sales amount
  - VAT collected
  - Total purchase amount
  - VAT paid
  - Net VAT liability

---

### 8. Balance Confirmation

This report summarizes **party balances across a period**.

It answers:

> "For each party, what was the opening balance, what transactions occurred during the period, and what is the closing balance?"

#### Report Structure

- Opening Balance
- Period Transactions
- Closing Balance

#### Key Logic

- Opening balance is shown as a **net figure**:
  - Either debit or credit side is non-zero (never both)
- Closing balance applies the **same net logic** after adding the period movements.

---

### 9. Sales Cancellation Register

This report lists **all cancelled sales invoices**.

#### Features

- Displays financial details of cancelled invoices
- Provides an **audit trail**
- Tracks **user activity**, including:
  - Who cancelled the invoice
  - Cancellation details
- Includes financial figures such as:
  - Discount
  - VAT
  - Taxable amount

---

### 10. Audit Trail Report

This report tracks **document creation and modification activity**.

#### Key Questions Answered

- Who created the document?
- Who modified it?
- When was it modified?

#### Features

- Export reports based on filters such as:
  - This week
  - Last week
  - Month
  - Quarter
  - Year
- Supports **Bikram Sambat custom date ranges**
- View or export:
  - All documents at once
  - Individual documents
  - Activity by a specific user

---

### 11. SQL Query Audit Logs

This report provides **field-level change tracking**.

#### Information Captured

- Who changed a field
- What field was changed
- When the change occurred
- Operation performed
- Document status before modification
- Document status after modification

#### Additional Details

- Displays **before and after field values**
- Provides a **summary column at the end of the report**

---

### IRD Format Reports

Nepal Compliance also includes **four additional reports designed according to the Inland Revenue Department (IRD) format**.

These reports follow **merged column formatting required by IRD**.

#### Available Reports

- **Purchase Register IRD**
- **Sales Register IRD**
- **Purchase Return Register IRD**
- **Sales Return Register IRD**

These reports produce **structured transaction registers required by Nepal's Inland Revenue Department (IRD)**.

They are available in the **IRD Format Reports section** under the **Nepal Compliance workspace**.

---

#### Important Considerations

- **Taxable vs Non-Taxable Items**
  - Items can be configured in **Item Master** using the field `is_nontaxable_item`.
  - If enabled, the item will be treated as **non-taxable**, and report calculations will adjust accordingly.

- **Fixed Asset Items**
  - For fixed asset items, the field `is_fixed_asset` must be enabled.

- **Foreign Customers or Suppliers**
  - If a Supplier or Customer belongs to a country **other than Nepal**, the country must be specified in the **Territory field** of the respective master.

- **Downloading IRD Reports**
  - Each report includes a **Download IRD Format** button.

  The exported IRD report includes:

  - Nepali report title
  - Rule citation
  - PAN
  - Company name
  - Fiscal year