# Setup

New here? Follow [Getting Started](Getting-Started) first.

On installing Nepal Compliance app, the system automatically creates three main settings:

- Nepal Compliance Settings  
- CBMS Settings  
- IRD Certification  

---

# 1. Nepal Compliance Settings

The form has six tabs. The **Tools** menu at the top has **Create Tax Templates**, **Recompute Taxable Summary**, **Audit TDS Bases** and **Check Required Fields**.

### General tab

**Nepali Date**

| Field | Description |
|-----|-----|
| Enable Nepali Date | Turns on Nepali (BS) dates for exported reports |
| Date Format | Preferred date display format |

**Backdated Entries**

These rules apply only to the DocTypes listed in Restricted DocTypes. Users with an Allowed Role are exempt.

| Field | Description |
|-----|-----|
| Max Backdate Days Allowed | Blocks submitting a document dated more than this many days before today |
| Prevent Out of Sequence Doctype Submission | Blocks submitting a document dated earlier than one already submitted for the same company |
| Restricted DocTypes | DocTypes the rules apply to |
| Allowed Roles | Roles that can bypass the rules |

### Tax tab

| Field | Description |
|-----|-----|
| VAT Accounts | Sales and purchase VAT account per company. IRD reports take VAT only from these accounts |
| Use Legacy Calculation for IRD Reports | Calculates IRD report amounts with the older item-and-total method |
| Customer TDS Rate | TDS customers withhold when they pay a Sales Invoice |
| Maximum Short Payment Write Off | Largest amount one Payment Entry may write off as a short payment |

### Purchase tab

| Field | Description |
|-----|-----|
| Make Supplier Invoice Date Mandatory | A Purchase Invoice cannot be submitted without the supplier's invoice date |
| Make Purchase Invoice Attachment Mandatory | A Purchase Invoice cannot be submitted without the supplier's invoice attached |
| Restrict Duplicate Supplier Bill No | Blocks saving a Purchase Invoice whose supplier bill number is already used |
| Enable Non-VAT Supplier PAN Automation | Marks eligible Nepal supplier transactions as PAN/abbreviated bills |

### IRD Checks tab

IRD checks flag invoices in the IRD sales and purchase registers. They do not block saving or submitting.

| Section | Checks |
|-----|-----|
| Amounts and Numbering | VAT is 13% of the taxable amount, invoice total, Sales Invoice number sequence, credit and debit notes have an original invoice |
| Party Tax ID | Listed customer and supplier types or groups must have a valid Tax ID; optionally require a supplier Tax ID on every VAT purchase |
| Purchase Invoice Attachment | Purchase Invoices without a supplier invoice attached, optionally counting sidebar attachments and extra attachment fields |

### Printing tab

| Field | Description |
|-----|-----|
| Sales Invoice Print Format | Print format that opens first and is attached to emails |
| Print Format by Company | Per-company print format override |
| Print Formats (Invoice Stamp & Signature) | Per print format, whether submitted invoices carry the company stamp and the signature |

### Form Layout tab

| Field | Description |
|-----|-----|
| Use Nepal Essentials Tab | Opens invoices, orders and payment entries on a Nepal Essentials tab with the fields that matter for compliance |
| Extra Fields in Nepal Essentials | Further fields your organization fills in on every document |

#### BS Day Tracking

The hidden BS year, month and day fields track the current Bikram Sambat date. They drive features such as leave allocation on the first day of a Nepali month.

---

# 2. CBMS Settings

This section configures integration with the IRD Computer-Based Management System (CBMS).

To enable integration:

1. Enable **Configure CBMS**
2. Enter the following credentials

| Field | Description |
|-----|-----|
| Username | IRD portal username |
| Password | IRD portal password |
| PAN/VAT | Registered taxpayer number |

#### API Endpoints

The following URLs are automatically populated:

- Sales API URL  
- Credit Note API URL  

> If IRD changes these endpoints in the future, they must be updated manually.

#### Available Actions

**Sync Failed Invoice**

Synchronizes invoices that previously failed to sync with CBMS.

**Taxpayer Portal**

Opens the IRD taxpayer portal in a new tab.

---

# 3. IRD Certification

This section helps generate test data required for IRD Computer Billing certification.

### Generate Test Masters

Creates sample master records such as:

- Test Company *(only if the Company field is empty)*
- Test Address
- Test Customer
- Test Supplier

If a company is already specified, a new test company will not be created.

### Generate Test Data

Creates sample transactions including:

- Sales Invoices
- Purchase Invoices

### Clear Test Data

Available under:

Actions → Clear Test Data

This removes all generated test masters and transactions.

---

## Computer Billing Documents

This section lists documents required for IRD Computer Billing certification.

Each row includes:

- Document name
- File upload option
- File preview
- File replacement option

All uploaded documents can be downloaded together as:

- ZIP  
- PDF  

---

## Additional System Behavior

When Nepal Compliance is installed:

- Nepali Date (BS) support is available from the setup wizard.
- Fiscal Year can be created based on Nepali dates.
- Existing sites can also create BS-based fiscal years after installation.
- All date fields support Nepali dates.
- Custom reports export dates in BS format.

### Automatic Configuration Changes

During installation:

print_cancelled_invoice = enabled ( i.e printing of cancelled invoice is allowed.)

#### BS Date Fields

Some custom fields exist to store equivalent BS dates.
These fields remain for backward compatibility even though system fields now support BS dates.
