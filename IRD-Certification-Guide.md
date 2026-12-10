Businesses in Nepal that issue invoices from billing software need that software approved by the Inland Revenue Department (IRD). This page explains what Nepal Compliance provides for the approval, what you prepare yourself, and how to run the demo IRD asks for.

> IRD sets the requirements and can change them. Check the current procedure with IRD or your tax adviser before you apply. This guide covers what the app does; it is not legal advice.

Nepal Compliance is free and open source under GPL-3.0. Using it does not cost anything, but installing it does not make your system IRD-approved by itself. IRD approves the software together with the provider responsible for it, so several documents in the checklist come from that provider.

## Before you start

1. Finish the setup checklist in **Getting Started**: BS fiscal year, company PAN, VAT accounts and tax templates.
2. Print a test **Sales Invoice** with the **Sales Invoice Nepal Compliance** print format and check that your company details, PAN and VAT appear correctly.
3. Get CBMS credentials for IRD's **test server**. IRD reviews a Materialized View report from the test server, not from live CBMS.
4. Have a computer with AnyDesk ready. IRD may inspect the system remotely.

## The IRD Certification page

Open **Nepal Compliance > IRD Certification**. Only a System Manager can use it.

### Test data

IRD wants to see the software working on sample records. The page creates them for you and removes them afterwards.

1. **Company**: leave it empty to use a separate company called **Test Pvt Ltd** (recommended). Test invoices take numbers from the company's invoice series, so using your real company leaves gaps in its numbering.
2. Click **Generate Test Masters**. This creates a test company, customer, supplier, item and their addresses.
3. Click **Generate Test Invoices**. This creates draft sales and purchase invoices, with a credit note and a debit note against them. Submit them before the demo.
4. Every record created or deleted is listed in the **Test Data Log**.
5. After the demo, use **Actions > Clear Test Data**. It deletes only the records listed in the log.

### Document checklist

The **Computer Billing Documents** section lists the documents IRD asks for. Upload one file per document (PDF, JPG or PNG, up to 25 MB). The progress bar shows how many are uploaded, and **Download All (ZIP)** or **Download as One PDF** gives you everything in one file for submission.

| # | Document | Where it comes from |
|---|---|---|
| 1 | स्थायी लेखा नम्बर (PAN) | Your business |
| 2 | अनुसूची ३ अनुसारको निवेदन (application, Schedule 3) | IRD form, filled by you |
| 3 | अनुसूची २ (Schedule 2) | IRD form, filled by you |
| 4 | PAN प्रमाणपत्रको प्रतिलिपि (PAN certificate copy) | Your business |
| 5 | कम्पनी वा फर्म दर्ता प्रमाणपत्र (company or firm registration certificate) | Your business |
| 6 | कर चुक्ता प्रमाणपत्र (tax clearance certificate) | Your business |
| 7 | Official software setup file on a pen drive, and 2 signed copies of the software invoice between the software provider and your business | Software provider and your business |
| 8 | Tax Invoice / Invoice | Print a submitted test Sales Invoice |
| 9 | बीजकको Reprint गरिएको प्रति (reprinted invoice) | Print the same invoice again; it shows **Copy # of Original** |
| 10 | VAT Sales Register / Sales Report | **Sales VAT Register** or **Sales Register IRD** |
| 11 | Stock Report | ERPNext **Stock Balance** |
| 12 | Credit / Debit Note | Print the test credit and debit notes |
| 13 | रद्द बीजकको प्रति (cancelled invoice) | Cancel a test Sales Invoice and print it; see **Sales Cancellation Register** |
| 14 | रद्द पछि Stock Report (stock after cancellation) | **Stock Balance** again, after the cancellation |
| 15 | Audit Trail Report | **Audit Trail** report |
| 16 | CBMS Test Server Materialized View Report | **Materialized Report**, after the test invoices sync to the CBMS test server |
| 17 | अनुसूची ७ (Schedule 7) | Software provider |
| 18 | Data Backup व्यवस्था (backup arrangement) | Describe your backups; see [Backups](#backups) |
| 19 | Data Edit/Delete व्यवस्था, screenshot सहित (edit and delete controls) | Screenshots; see [Edit and delete controls](#edit-and-delete-controls) |
| 20 | User Manual | This wiki |
| 21 | System Architecture Design | Software provider |
| 22 | Software provider को PAN र Tax Clearance | Software provider |
| 23 | Software बिक्री बिल (software sale bill) | Software provider |
| 24 | पछिल्लो बिक्री बीजक (latest sales invoice) | Your latest real invoice |
| 25 | AnyDesk Number | Your computer |

## Running the demo

Use the test company for every step, in this order, and save a PDF of each print and report for the checklist.

1. **Invoice**: submit a test Sales Invoice and print it.
2. **Reprint**: print it again. The copy is marked **Copy # of Original**, with the count going up on every reprint.
3. **Return**: print the test credit note (sales return) and debit note (purchase return). Each must point to its original invoice in **Return Against**.
4. **Cancel**: cancel a test Sales Invoice and print it. Cancelled invoices stay in the system and appear in **Sales Cancellation Register**.
5. **Stock**: run **Stock Balance** before and after the cancellation.
6. **Registers**: run **Sales Register IRD** and **Purchase Register IRD** for the test period and use **Download IRD Format**.
7. **CBMS**: in **CBMS Settings**, enter the test-server credentials, use **Edit Endpoints** to point the sales and credit note URLs at the test server IRD gives you, and tick **Send Invoices to IRD CBMS**. Submit a new test invoice, then run **Materialized Report** and check it shows as synced.
8. **Audit**: run **Audit Trail** to show the change history of each test document, with who made each change and when.

## Edit and delete controls

- A submitted invoice cannot be changed. Corrections go through a credit or debit note, or cancel and amend.
- A submitted Sales or Purchase Invoice cannot be deleted. Trying it shows "Deletion of … is not allowed due to compliance rule." Take a screenshot of that message for document 19.
- Cancelled invoices are kept and can still be printed.
- **Nepal Compliance Settings > Backdated Entries** can block invoices dated too far back or out of sequence. Mention it if IRD asks how backdating is controlled.

## Backups

Nepal Compliance runs on Frappe, which backs up the database and files on a schedule and on demand (`bench --site <site> backup --with-files`). For document 18, describe how often you back up, where the copies are kept (ideally off the server), and how you would restore them.

## After approval

1. In **CBMS Settings**, switch the endpoints back to the live IRD URLs, enter your live credentials, and keep **Send Invoices to IRD CBMS** ticked.
2. Clear the test data from **IRD Certification > Actions > Clear Test Data**.
3. Watch the **CBMS Failed Invoices** card in the Nepal Compliance workspace and resend any that fail.

## Related

- [Getting Started](Getting-Started)
- [Nepal Compliance Settings](Nepal-Compliance-Settings)
- [Accounting and Billing Compliance](Accounting-and-Billing-Compliance)
