# Setup

On installing Nepal Compliance app, the system automatically creates three main settings:

- Nepal Compliance Settings  
- CBMS Settings  
- IRD Certification  

---

# 1. Nepal Compliance Settings

This section manages document submission rules and date configurations.

### Prevent Out of Sequence Doctype Submission

When enabled, the system prevents backdated document submissions that could break invoice numbering order.

#### Configuration Fields

| Field | Description |
|-----|-----|
| Max Backdate Days Allowed | Maximum number of days a document can be backdated |
| Restricted Doctypes | Doctypes where sequence enforcement is required |
| Allowed Roles | Roles that can bypass the restriction |

#### Date Format

Users can select their preferred system date display format.

#### BS Day Tracking

Tracks Bikram Sambat (BS) days.  
This is mainly used for features like leave allocation based on the first day of a Nepali month.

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
