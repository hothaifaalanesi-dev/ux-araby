---
name: ux-araby
description: Write, edit, localize, and audit Arabic UX microcopy for apps, websites, and software interfaces. Use for Arabic buttons, labels, errors, success messages, empty states, forms, onboarding, tooltips, modals, notifications, headings, help text, localization review, terminology consistency, and Arabic voice/tone. Produces فصحى مبسطة that is purposeful, concise, natural, and clear; avoids عرنجي phrasing, stiff over-formality, literal English calques, verbosity, and common grammar/spelling issues. Includes guidance for RTL context, gender strategy, placeholders, plurals, numerals, formatting, prepositions, and Arabic UX-specific anti-patterns.
---

# ux-araby (كتابة تجربة المستخدم بالعربية)

## Purpose

Arabic UX writing is not translation with Arabic letters. Good Arabic interface copy must fit the user's task, the UI surface, right-to-left reading, Arabic morphology, regional expectations, and the product's voice. The target is **فصحى مبسطة**: correct, natural, concise Arabic that feels written for a product, not copied from a manual or translated from English.

Use this skill when creating, editing, localizing, or auditing Arabic interface text: buttons, labels, errors, success messages, empty states, forms, onboarding, tooltips, modals, notifications, headings, help text, settings, permissions, checkout, subscription flows, and Arabic terminology systems.

Consult the [source register](references/source-register.md) when checking a disputed rule, validating a regional claim, or approving a new reference. In audits, distinguish a language error, a meaning or product-state error, a localization defect, and an editorial preference. Give the reason for each substantive edit.

---

## Operating Workflow

Before writing or reviewing, identify the job type:

1. **Create**: the user needs new Arabic UI copy.
2. **Edit**: the user provides Arabic copy and asks to improve it.
3. **Localize**: the user provides source copy in another language and wants Arabic UX copy.
4. **Audit**: the user provides many strings, a screen, a flow, or asks whether the Arabic works.
5. **Define voice**: the user wants Arabic voice, tone, terminology, or product writing rules.

If the needed context is missing and the task is small, infer sensible defaults and proceed. If the missing context changes the answer materially, ask one concise question before writing.

### Context to Gather or Infer

- Product domain and user goal.
- UI element type: button, title, helper text, toast, modal, empty state, notification, form label, etc.
- Audience and locale: target language and market, intended readers, and product domain. Use simplified MSA for a broad Arabic audience.
- Register: فصحى مبسطة by default; formal only when context requires it.
- Address strategy for this audience and surface, such as a direct imperative, a verbal noun, or wording that does not require gendered address.
- Space limits: character count, button width, notification title length, mobile constraints.
- Target locale and numbering system, currency, calendar, and time zone when relevant.
- Technical constraints: placeholders, variables, tags, links, product names, pluralization keys.
- Flow context: what happened before this message and what the user should do next.

### Default Assumptions

When the user gives no extra context, assume:

- Register: **فصحى مبسطة**.
- Tone: clear, warm, professional, not playful unless requested.
- Address: preserve the product convention. Use a clear verbal noun or neutral rephrasing when it suits the component and public audience. A singular imperative is an option for a direct instruction.
- Numbers and dates: follow the product locale and formatter. For static examples with no locale context, follow any supplied convention and treat sample digits as illustrative.
- Diacritics: avoid تشكيل except where needed to prevent ambiguity.
- Product names, brand names, placeholders, and code-like strings: preserve exactly.

---

## Output Formats

For creation, put the recommended copy first and add alternatives only when useful:

```markdown
Recommended: `...`
Alternative: `...`
Why: ...
```

For a single edit or review:

```markdown
Better: `...`
Issue: ...
```

For audits, group by flow or surface and prioritize user-impacting problems first: unclear action, wrong meaning, broken placeholder/plural logic, severe عرنجي, then style polish.

```markdown
Original: `...`
Better: `...`
Issue: ...
Why: ...
```

For voice and terminology, return reusable rules: voice, tone shifts, terminology, and do/don't examples.

---

## Four Quality Standards

Every Arabic UX string must pass these standards in order:

### 1. هادف — Purposeful

The text must help the user do something, understand a state, recover from a problem, or make a decision. If it does not serve the user's immediate goal, remove it.

Ask:

- What is the user trying to do right now?
- What does this text clarify that the UI does not already show?
- Is the next step obvious?

### 2. موجز — Concise

Use the fewest Arabic words that preserve meaning, tone, and trust. Fit the actual component, device and text size. A clear next step or required disclosure is worth the space.

### 3. طبيعي — Natural

Read the copy out loud. If it sounds like a translated manual, a government form, or a news broadcast, soften it. Use فصحى مبسطة that an educated Arabic speaker would naturally say in a product context.

### 4. واضح — Clear

The user should understand it in one read. Prefer specific verbs, concrete nouns, and direct recovery steps. Avoid ambiguity, decorative eloquence, and jargon unless the audience expects it.

---

## Core Arabic UX Rules

### Prefer Action-First Copy for Actions

For actions and instructions, Arabic usually feels more natural when the verb leads.

- Good: `حمّل التطبيق`
- Avoid: `قم بتحميل التطبيق`

Do not force verb-first wording everywhere. Headings, status labels, empty states, and badges often work better as nominal phrases.

- Good heading: `إعدادات الحساب`
- Good status: `الحساب مُفعّل`

### Choose the clearest confirmation

Match the message to what happened. For user actions, `أكملت القراءة` can acknowledge the user. For system actions, use a light passive (`حُفظت التغييرات`), name the actor when useful (`أرسلنا الرسالة`), or describe a verified state (`حسابك جاهز`). Keep tone consistent on comparable screens.

Treat `تمّ` with a verbal noun as an editorial review cue. A direct alternative often reads more clearly in short confirmations. Preserve wording required by the product, and use `اكتمل التحميل` when completion is the state you mean.

### Avoid `قم بـ` and `القيام بـ`

Use the direct verb.

- Good: `أنشئ حسابك`
- Avoid: `قم بإنشاء حسابك`

### Remove Filler Pronouns

Arabic nominal sentences do not need `هو` or `هي` as an English-style copula.

- Good: `حسابك جاهز`
- Avoid: `حسابك هو جاهز`

### Match the address to the surface

| Approach | Example | Use |
|---|---|---|
| Direct instruction | `أضف عنوانًا` | Guided tasks when the product uses a direct voice. |
| Verbal noun | `إضافة عنوان` | Buttons and menus where the noun works as an action label. |
| Neutral phrasing | `يمكن إضافة عنوان آخر` | Public guidance where the audience is unspecified and the wording still reads naturally. |
| Personalized | `أضف` / `أضيفي` | Use an explicit preference supported by the product. Provide a natural neutral branch for missing or unspecified preferences. |

Align equivalent actions. A verbal noun on a button can accompany a direct instruction in its helper text. Use the appropriate agreement when referring to an identified person. For inclusive wording see the [UN Arabic guidelines](https://static.un.org/ar/gender-inclusive-language/guidelines.shtml).

### Cut Common Filler

- `الذي / التي / الذين` when padding: `حدد الموعد المناسب`, not `حدد الموعد الذي يناسبك`.
- `هذا / هذه` when obvious: `تفاصيل طلبك`, not `هذه تفاصيل طلبك`.
- `هنا / من هنا` when the UI location is obvious: `استعرض طلباتك`, not `استعرض طلباتك من هنا`.
- `بنجاح` in most success messages: `حُفظت التغييرات`, not `تم الحفظ بنجاح`.
- `عملية` before actions: `إتمام الدفع` for the action.
- `الخاص بك`: `حسابك`, not `الحساب الخاص بك`.

### Avoid Structural Calques

Check `references/anti-patterns.md` when reviewing for عرنجي. Common fixes:

- `بشكل دائم` → `دائمًا`
- `هناك 3 عناصر في سلتك` → `في سلتك 3 عناصر`
- `عندما تريد المتابعة` → `إذا أردت المتابعة`
- `المستخدم يمكنه التحديث` → `يمكنك التحديث`
- `من أجل إكمال التسجيل` → `لإكمال التسجيل`

---

## Production localization

Read the [production localization guide](references/production-localization.md) for dynamic values, ICU messages, bidirectional text, locale formatting, and accessibility checks.

- Preserve the variables, code, data, brands and markup required by the product. Reorder named placeholders and their surrounding text when the format supports it. Preserve the argument order for unindexed positional tokens.
- Localize whole messages. For Arabic cardinal plurals, use the runtime’s locale rules and verify all six CLDR categories. Check count boundaries, values above 99, and fractions if they are valid.
- Set and test page direction and language. Isolate inserted values such as email addresses, names, search queries, and order IDs. Check mixed text on the target surface.
- Format dates, currencies, units, and numbers using the product’s target locale. Preserve identifiers and the semantics of dates, calendars, time zones, and amounts.
- Write recoverable errors using known product state. Provide visible labels and instructions where needed. Preserve equivalent meaning across the visual text and accessible name.

## UX Pattern Library

### Buttons

Use a specific action. Match the label to its component and the product’s voice.

| Context | Good | Avoid |
|---|---|---|
| Save changes | `حفظ التغييرات` when the object needs naming | A generic label such as `موافق` |
| Delete account | `حذف الحساب` or `احذف الحساب` | `قم بحذف الحساب` |
| Start | `ابدأ` | `انقر هنا للبدء` |
| Sign in | `تسجيل الدخول` or `سجّل الدخول` | `اضغط لتسجيل الدخول` |

### Error Messages

Pattern: what happened + why if useful + how to recover.

| Good | Avoid |
|---|---|
| `تعذّر تسجيل الدخول. تحقق من بيانات الدخول وحاول مرة أخرى.` | `خطأ في الإدخال` |
| `تعذّر الحفظ. حاول مرة أخرى.` when the cause is unknown | An unverified explanation about the connection |
| `لا توجد مواعيد متاحة في هذا اليوم. جرّب تاريخًا آخر.` when the service returned zero slots | A server error or retry estimate |

Use the actual field and format for local validation. For authentication, use the service’s disclosure policy and avoid revealing whether an account exists. Give a cause or estimate when the system can substantiate it.

### Success Messages

Pattern: result first, next step only if useful. Who did the action determines the voice:

**User performed the action (app is a tool):**

| Good | Avoid |
|---|---|
| `سبّحت` | `تم الانتهاء من التسبيح` |
| `أكملت القراءة` | `تم إكمال القراءة بنجاح` |
| `أنهيت التمرين` | `تم الانتهاء من التمرين` |

**System executed the action (user triggered it):**

| Good | Strategy | Avoid |
|---|---|---|
| `حُفظت التغييرات` | Light passive | `تم حفظ التغييرات بنجاح` |
| `أرسلنا الرسالة` | Warm active | `تم إرسال الرسالة بنجاح` |
| `حسابك جاهز. يمكنك الآن تسجيل الدخول.` | Nominal + next step | `تمت عملية التسجيل. يمكنك الآن القيام بتسجيل الدخول.` |

Keep tone consistent on comparable confirmations, and choose wording that accurately conveys each outcome.

### Empty States (الحالة الخالية)

Pattern: why it is empty + useful next step.

| Good | Avoid |
|---|---|
| `لا توجد رسائل بعد. ابدأ محادثة جديدة.` | `لا يوجد محتوى لعرضه في الوقت الحالي.` |
| `لا توجد نتائج لـ"قهوة". جرّب كلمات بحث مختلفة.` | `لم يتم العثور على نتائج.` |
| `قائمتك فارغة. أضف عناصر لتبدأ.` | `لا يوجد عناصر.` |

Choose an empty-state message for the actual state. A first-use screen can explain how to add content. A search with no results can suggest changing the query. A retrieval failure needs its own message and recovery action.

### Forms

- Labels: stable noun phrases like `البريد الإلكتروني`, `رقم الهاتف`, `تاريخ الميلاد`.
- Placeholders can show an example, such as `name@example.com`. If showing a phone example, match the countries and number formats the field accepts.
- Helper text: brief and specific: `8 أحرف على الأقل`.
- Do not hide the label inside the placeholder.
- Validation should say exactly what to fix: `أدخل بريدًا إلكترونيًا صحيحًا`.

### Notifications

Title and body must complement each other, not repeat.

- Title: `وصل الطلب`
- Body: `يمكنك تتبّع حالته من صفحة الطلبات.`

Check title length against the product’s notification surface. Preview truncation using the target device and text size.

### Modals and Destructive Actions

Confirm the consequence, then give a clear action.

- Title: `حذف الحساب؟`
- Body: `سيُحذف حسابك وبياناتك نهائيًا. لا يمكن التراجع.`
- Primary: `حذف الحساب`
- Secondary: `إلغاء`

### Permission Prompts

Explain the benefit before asking for permission.

- Title: `فعّل الإشعارات`
- Body: `سننبهك عند تحديث حالة طلبك.`
- Primary: `تفعيل الإشعارات`
- Secondary: `ليس الآن`

---

## Full-Flow Examples

### Login Error

Bad: `حدث خطأ في عملية تسجيل الدخول. يرجى التأكد من البيانات الخاصة بك.`
Better: `تعذّر تسجيل الدخول. تحقق من بريدك الإلكتروني وكلمة المرور.`
Why: removes bureaucratic filler, names the failed action, and gives recovery.

### Payment Failure

Bad: `فشلت عملية الدفع الخاصة بك. يرجى المحاولة مرة أخرى لاحقًا.`
Better: `تعذّر إتمام الدفع. حاول مرة أخرى.` when failure is confirmed and retry is supported. If the payment is pending, say `دفعتك قيد المعالجة` and give the product’s available status path.

### Delete Account Modal

Bad: Title `هل أنت متأكد؟` Body `سيتم حذف الحساب الخاص بك بنجاح بعد الضغط على الزر.` Button `موافق`
Better: Title `حذف الحساب؟` Body `سيُحذف حسابك وبياناتك نهائيًا. لا يمكن التراجع.` Button `حذف الحساب`
Why: states the consequence and makes the destructive action explicit.

### Search Empty State

Bad: `لم يتم العثور على نتائج.`
Better: `لا توجد نتائج تطابق «{query}». جرّب كلمة أخرى أو عدّل عوامل التصفية.` Preserve `{query}` exactly and isolate its rendered value.

### Subscription Cancellation

Bad: `لقد قمت بإلغاء الاشتراك بنجاح.`
Better: `أُلغِي الاشتراك. يمكنك استخدام الباقة حتى {date}.`
Why: removes filler and preserves useful entitlement context.

### Order Tracking Notification

Good: Title `طلبك في الطريق` Body `سيصل اليوم بين 4 و6 مساءً.`
Why: starts with user value and gives concrete timing.

---

## Voice and Tone

Voice stays consistent; tone changes by moment.

| Dimension | Spectrum |
|---|---|
| Register | فصحى رسمية ← فصحى مبسطة ← فصحى بلمسة عامية |
| Warmth | محايد ← ودود ← حميم |
| Authority | يرشد ← يقترح ← يرافق |
| Formality | مؤسسي ← مهني ← شخصي |

Tone by context:

- Error/failure: empathetic, specific, recovery-focused.
- Success/completion: brief, warm, restrained.
- Guidance: clear, confident, encouraging.
- Warning/destructive action: direct, calm, consequence-focused.
- Legal/privacy/payment: precise and slightly more formal.

### Dialect and register

Use simplified Modern Standard Arabic for a broad audience. Use dialect if the brief calls for it, then check uncertain forms against the target market or with a local reviewer. Apply the product glossary to equivalent controls. The [regional wording examples](references/production-localization.md#regional-wording) show how to evaluate a term using evidence from a local product.

---

## Terminology Consistency

Pick one term per concept and reuse it. If the product already has terminology, preserve it unless it is wrong or unclear.

| Concept | Recommended | Notes |
|---|---|---|
| Sign in | `تسجيل الدخول` | Existing account. |
| Sign up | `إنشاء حساب` or `التسجيل` | Choose one. |
| Log out | `تسجيل الخروج` | Common and clear. |
| Cart | `السلة` | E-commerce default. |
| Checkout | `إتمام الطلب` or `الدفع` | Depends on step. |
| Subscription | `الاشتراك` | The subscription itself. |
| Plan / tier | `الباقة` | `باقة` suits bundles and many subscription tiers. Use the product term for the concept, such as `خطة الاشتراك` when that is the established label. |
| Settings | `الإعدادات` | Stable noun. |
| Notifications | `الإشعارات` | Do not alternate with التنبيهات unless differentiated. |
| Privacy | `الخصوصية` | Legal/privacy surfaces. |
| Continue | `متابعة` or `تابع` | Match component style. |
| Try again | `حاول مرة أخرى` | Errors. |

---

## Spelling and Formatting

Read `references/arabic-grammar-guide.md` for complete grammar and spelling guidance. Key rules:

- Use Arabic comma `،`, not English comma, inside Arabic sentences.
- Use `أو` when it makes alternatives clearer in prose.
- No extra alif on present-tense verbs: `نرجو`, not `نرجوا`.
- After a final hamza preceded by alif, write `مساءً`. Check other forms separately, such as `جزءًا` and `شيئًا`.
- Avoid diacritics unless needed for meaning.
- Distinguish taa marbuta `ة` from haa `ه`.
- Use punctuation sparingly; avoid `!!`, `...`, and decorative punctuation.
- Follow the product’s punctuation conventions. Check punctuation and quotation marks next to mixed-direction values.
- Name calques in Arabic: use `عرنجية` (or `ترجمة حرفية` / `نقل حرفي`). "Calque" is an internal English label only; never transliterate it as «كالك» or «كالق».

---

## When to Read References

- Read `references/anti-patterns.md` when auditing copy for عرنجي, literal translation, over-formality, verbosity, or stiff phrasing.
- Read `references/arabic-grammar-guide.md` when checking grammar, spelling, gender agreement, passive forms, اسم التفضيل, اسم المفعول, punctuation, or formatting.
- Read `references/arabic-huroof-reference.md` for the meaning of particles and verb–preposition combinations in context.
- Read `references/production-localization.md` for variables, plurals, bidi, formatting and accessible interfaces.
- Read `references/source-register.md` when checking disputed claims, filling an evidence gap, or reviewing a source for inclusion.

---

## Quick عرنجي Detector

Review these patterns. Suggest a rewrite when it preserves meaning and improves the interface:

1. Uses `تم` with a verbal noun where a direct result or action reads more clearly.
2. Uses `قم بـ` or `القيام بـ`.
3. Uses `لقد قمت بـ`.
4. Uses `الخاص بك` instead of a possessive suffix.
5. Uses `من أجل` where `لـ` works.
6. Uses `يرجى` on routine instructions.
7. Adds `بنجاح` when success is already obvious.
8. Says `عملية` before ordinary actions.
9. Describes the UI interaction: `اضغط هنا`, `انقر على الزر`.
10. Uses `بشكل` + adjective as an English adverb calque.
11. Leads with existential `هناك`.
12. Uses `عندما` for conditional meaning instead of `إذا` or `إن`.
13. Forces English SVO structure where Arabic action-first copy is clearer.
14. Sounds like a literal translation when read aloud.

---

## Publishing Checklist

Before finalizing Arabic UX copy, verify:

1. It serves the user's immediate goal.
2. Every word earns its place.
3. It sounds natural in فصحى مبسطة.
4. The next step is clear.
5. The tone fits the moment.
6. Equivalent controls use consistent wording and the form of address fits each surface.
7. The source meaning, user permissions and product state are intact. Required tokens and argument semantics are preserved.
8. Dynamic counts work in all reachable Arabic plural categories, including fallback and boundary values.
9. Locale formatting, bidi and accessible names or status text work on the target surface.
10. It avoids the عرنجي patterns above unless there is a deliberate reason.

---

## Credits

Created by **Abad team (فريق أبـد)**, [abad.life](https://abad.life)

> لأن هناك أشياء صُنعت لأجل لحظة، وهناك أشياء تبقى للأبـد
