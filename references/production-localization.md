# Production localization for Arabic interfaces

Use this reference when rendering values at runtime, adapting strings for a specific locale, or reviewing an interface in context. Read the actual resource format and use the target runtime’s parser and formatter.

## Message contracts

- Keep argument names, types, required values, application-defined selectors and offsets compatible with the source interface. Add Arabic plural category branches when the localization format permits them. Preserve the meaning of exact-number and nonplural selectors. Move a named or indexed argument as a whole when the format supports it. For unindexed positional tokens such as `%s` and `%d`, preserve binding order or have the implementation adopt positional formatting it supports.
- Keep tags valid, preserve intended emphasis and links, and move paired markup together if needed. Keep URLs, email addresses, codes, IDs, filenames, and approved product names intact.
- Translate complete messages and complete plural branches. Translate the branch text, keeping the resource’s format and fallback behavior. Ask for the format before supplying a drop-in resource if the contract is unclear.
- Check what a variable contains. A formatted amount, a raw number, a date object, and a free-text name require different handling. Format only raw values intended for display, once. Preserve any protected data and product-specific state.

[ICU message formatting](https://unicode-org.github.io/icu/userguide/format_parse/messages/)

## Arabic cardinal plurals

Use the runtime’s Arabic rules. In the CLDR table `n` represents the numeric value used for selection. Values such as 1 and 1.0 can select the same Arabic category. A nonintegral value such as 3.5 does not satisfy an integer remainder range.

| Key | CLDR condition | Example values |
|---|---|---|
| `zero` | `n = 0` | 0 |
| `one` | `n = 1` | 1 |
| `two` | `n = 2` | 2 |
| `few` | `n % 100 = 3..10` | 3, 10, 103, 110 |
| `many` | `n % 100 = 11..99` | 11, 99, 111, 199 |
| `other` | Remaining values | 100, 101, 102, 200, 1000, 1.5, 3.5 |

Keys select strings. The noun, its case, and surrounding agreement depend on the sentence. For instance, `رسالتان` works as a standalone count, while `استلمت رسالتين` needs the oblique dual. Use ordinal and range formatting separately.

The following is an ICU MessageFormat example for a standalone, nonnegative integer inbox count. In this example `other` uses a count label that also works above 99. If the product uses a different syntax, port the decision to its actual format.

~~~icu
{count, plural,
  zero {لا توجد رسائل}
  one {رسالة واحدة}
  two {رسالتان}
  few {# رسائل}
  many {# رسالة}
  other {عدد الرسائل: #}
}
~~~

In ICU plural syntax, `other` is required. An explicit selector such as `=0` matches an exact input and takes precedence over a category. The unquoted `#` prints the locale-formatted number after any offset. Preserve an existing offset and check the wording around it. Confirm that the plural selection and displayed precision agree if inputs can be rounded. For a count that is integer-only, keep decimal tests at the selector level and validate the product’s input separately.

Test the runtime with 0, 1, 2, 3, 10, 11, 99, 100, 101, 102, 103, 110, 111 and 1000. When fractions are supported, test values such as 1.5 and 3.5 and the product’s rounding behavior. Check singular and dual with the count embedded in the actual sentence.

[CLDR Arabic cardinal rules](https://www.unicode.org/cldr/charts/49/supplemental/language_plural_rules.html#ar) · [ICU PluralFormat](https://unicode-org.github.io/icu-docs/apidoc/released/icu4c/classicu_1_1PluralFormat.html)

## Bidirectional text

- In an Arabic web document, declare an appropriate language and `dir="rtl"` independently. A general Arabic page can use `<html lang="ar" dir="rtl">`. Use a regional language tag where applicable.
- Isolate a known left-to-right value with a tightly wrapped element such as `<bdi dir="ltr">name@example.com</bdi>`. For user-supplied names and queries of unknown direction, use `<bdi>…</bdi>` or a tightly wrapping element with `dir="auto"`. Insert user values as escaped text using the application’s templating path.
- Where markup is unavailable, use the platform’s bidi formatter or its support for Unicode isolates. If code points are needed, use the documented isolate and matching PDI. Keep the original value intact for copying, validation, and submission.
- Check the rendered sentence with punctuation, quotation marks, brackets, Latin names, an email address, an order ID, an Arabic name, and a mixed query. On screens with forms or copy-to-clipboard actions, check typing, selection and the copied value. Preview wrapping and truncation in the target font at a narrow viewport.

[W3C structural RTL](https://www.w3.org/International/questions/qa-html-dir) · [W3C inline bidi](https://www.w3.org/International/articles/inline-bidi-markup/) · [Unicode bidi algorithm, isolates](https://www.unicode.org/reports/tr9/) · [Arabic and Persian Layout Requirements, draft](https://www.w3.org/TR/alreq/)

## Regional wording

For an interface serving several Arabic markets, use `رقم الهاتف` when the field accepts any supported phone type, and `رقم الهاتف المحمول` when the action requires a mobile number. For a regional product, start with its own glossary and equivalent screens. If the product has no precedent, use examples from local products for the same task and check that the wording describes what the field or service accepts.

The examples below describe the cited services. Use them to evaluate options for a similar surface. Test a new regional term on the actual interface with local readers where possible.

| Locale | What the source shows | Source |
|---|---|---|
| `ar-SA` | `رقم الجوال` for changing a mobile number. | [Saudi National Platform](https://my.gov.sa/ar/services/2847319) |
| `ar-EG` | `رقم المحمول` on the account registration form. Another screen on the same page uses `رقم الهاتف المسجل`. | [Egyptian Ministry of Interior](https://www.moi.gov.eg/Account/RegisterUser) |
| `ar-AE` | `المتعامل` is prescribed for federal service users in that design system. Identify the intended role before adopting it. | [UAE design system, content](https://designsystem.gov.ae/ar/guidelines/content) |
| `ar-MA` | `تدبير` for managing a digital identity and `رقم الهاتف` for a contact identifier. | [Moroccan digital identity portal](https://www.identitenumerique.ma/faq.html?lang=ar) |
| `ar-TN` | `تحيين` for updating data and `الخلاص الإلكتروني` for paying bills. These examples come from the service launch announcement. | [Tunisian Ministry of Communication Technologies](https://www.mtc.gov.tn/index.php?L=1&cHash=91b701c0a3db1d9b1f02f09049ff06ee&id=119&tx_ttnews%5Btt_news%5D=5194) |
| `ar-IQ` | `رقم الهاتف` and `البريد الإلكتروني` as sign-in options. Describe the sign-in method supported by the product. | [Iraq’s Ur portal](https://ur.gov.iq/index/show-eservice/51315/10065/org) |
| `ar-SD` | `رقم الموبايل` in the Bankak sign-in description. The same source uses `الهاتف الجوال` elsewhere. | [Bank of Khartoum, Bankak](https://bankofkhartoum.com/sudan/ar/digital/bankak/bankak-account) |
| `ar-YE` | `رقم الموبايل` in the merchant-payment flow and `رقم الهاتف` in its help heading. | [Yemen Wallet, customer guide, p. 13](https://yemen-wallet.ye/wp-content/uploads/2024/07/دليل-خدمات-العملاء.pdf#page=13) |

## Regional numbers, dates and money

Use the target locale and local formatter, such as `Intl.NumberFormat` and `Intl.DateTimeFormat` on the web. Confirm the numbering system (`latn` for `0123`, `arab` for `٠١٢٣`, and `arabext` for `۰۱۲۳` where relevant). A locale or product requirement may specify a different numbering system from the runtime default.

Confirm the currency code, amount, precision, time zone, calendar and date meaning. For measurements, format the unit and number together, and verify that the selected unit style displays an explicit numeral where required. Test 1 and 2 as well as fractional precision. Display the product’s currency consistently, including in confirmation and receipt views. Keep a fixed price, a starting price, a maximum discount and a recurring charge distinct. For phone numbers, verification codes, tracking IDs, and other identifiers, follow the input and display contract for the underlying value.

Use locale-generated month names. December, for example, can appear as `ديسمبر`، `دجنبر` or `كانون الأول`. The locale governs display conventions. Choose the calendar and time zone according to the product’s requirements or the user’s settings. For an exact deadline, preserve the original instant and display the applicable zone when it helps avoid ambiguity. Test a date near midnight and confirm the calendar and precision.

[CLDR numbers](https://unicode.org/reports/tr35/tr35-numbers.html) · [CLDR dates](https://www.unicode.org/reports/tr35/tr35-dates.html) · [ECMA-402](https://tc39.es/ecma402/)

## Accessible copy and review

- Give inputs stable visible labels and add useful instructions or examples where needed. Identify the field and the detected error in text. Suggest a recovery action when it is known and appropriate.
- Keep the visible label in the accessible name where WCAG label-in-name applies. Make button text and link purpose meaningful in their applicable context.
- Set the page language and mark language changes when required. Provide status messages to assistive technologies without moving focus where applicable. Test the rendered interface with a screen reader when reviewing implementation behavior.
- Distinguish pending, failed, empty, and completed states. For example, `دفعتك قيد المعالجة` belongs to a pending payment. Give an action that is safe for that state.

[WCAG 2.2, §§ 2.4.4, 2.5.3, 3.1.1–3.1.2, 3.3.1–3.3.3, 4.1.3](https://www.w3.org/TR/WCAG22/) · [Authorized Arabic translation of WCAG 2.1](https://www.w3.org/Translations/WCAG21-ar/)
