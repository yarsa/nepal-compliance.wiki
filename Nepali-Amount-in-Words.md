Invoices, orders, payments, journal entries and salary slips show the total in words, such as "NPR Five Crore Twenty Lakh Three Thousand only." Nepal Compliance writes these words with the Nepali numbering system: lakh, crore, arba and kharba. You can have them in English or in Nepali.

## How amounts are written

| Amount | English (default) | Nepali |
|---|---|---|
| 1,00,000 | NPR One Lakh only. | रुपैयाँ एक लाख मात्र |
| 5,20,03,000 | NPR Five Crore Twenty Lakh Three Thousand only. | रुपैयाँ पाँच करोड बिस लाख तीन हजार मात्र |
| 1,500.50 | NPR One Thousand Five Hundred and Fifty Paisa only. | रुपैयाँ एक हजार पाँच सय र पचास पैसा मात्र |
| 1,00,00,00,000 | NPR One Arba only. | रुपैयाँ एक अर्ब मात्र |
| 1,00,00,00,00,000 | NPR One Kharba only. | रुपैयाँ एक खर्ब मात्र |

Without Nepal Compliance, ERPNext would write 1,00,00,00,000 as "One Hundred Crore" or "One Billion", depending on the number format.

## Choosing English or Nepali

1. Open **Nepal Compliance Settings** and go to the **Printing** tab.
2. Under **Amount in Words**, set **Amount in Words Language** to **English** or **Nepali**.
3. Save.

The choice applies to the whole site, from the next time each document is saved. You need permission to edit Nepal Compliance Settings, usually the System Manager role.

## Where it applies

The words are written when a document is saved, on:

- **Selling:** Quotation, Sales Order, Delivery Note, Sales Invoice, POS Invoice
- **Buying:** Supplier Quotation, Purchase Order, Purchase Receipt, Purchase Invoice, Subcontracting Receipt
- **Accounting:** Payment Entry, Journal Entry
- **Payroll:** Salary Slip

Both amounts get the words: the one in the document's currency and the one in the company currency.

## Other currencies

- **NPR** always uses lakh, crore, arba and kharba, whatever number format the currency has.
- **Nepali script** applies only to NPR. A USD invoice stays in English even when the setting is Nepali.
- **Other currencies** keep ERPNext's own words, such as "USD One Million only." The exception is a currency whose number format is `#,##,###.##`: it also gets lakh and crore.

## Things to know

- **Documents saved before you change the setting** keep their old words. Open and save a draft to update it. A submitted document is updated the next time it is saved, for example by **Update Items** on a Sales Order.
- **Very large amounts:** in English, amounts above 99 kharba fall back to ERPNext's words. In Nepali they continue, e.g. "एक सय खर्ब".
- **Spelling:** the Nepali number words follow the list on [Omniglot](https://www.omniglot.com/language/numbers/nepali.htm), e.g. बिस, तिस and चालिस. Report a word you think is wrong on [GitHub](https://github.com/yarsa/nepal-compliance/issues).

## In print formats

Print formats show the stored words with `{{ doc.in_words }}`, or `{{ doc.total_in_words }}` on a Salary Slip and `{{ doc.total_amount_in_words }}` on a Journal Entry.

To print the other language as well, for example Nepali on an English site, add a **Custom HTML** block with:

```
{{ nepali_money_in_words(doc.grand_total, doc.currency, "Nepali") }}
```

Use `doc.rounded_total` instead of `doc.grand_total` if your invoices use rounded totals. The last argument is `"English"` or `"Nepali"`. Leave it out to follow the setting.

## For developers

- The words are set by a `validate` and `before_update_after_submit` hook, after ERPNext has filled them in. The app does not patch Frappe's `money_in_words` or `in_words`.
- The code is in `nepal_compliance/amount_in_words.py`.
