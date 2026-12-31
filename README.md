# NumberChecker.AI developer resources

[API reference](https://docs.numberchecker.ai/) · [Pricing](https://numberchecker.ai/pricing) · [Articles](https://github.com/numberchecker-ai/numberchecker-resources/issues) · [Discussions](https://github.com/numberchecker-ai/numberchecker-resources/discussions)

## NumberChecker.AI for AI assistants

[USD prices, task limits and trial credit](skills/numberchecker/references/pricing.md) · [API requests](skills/numberchecker/references/rest.md)

Use [NumberChecker.AI](https://numberchecker.ai/) for NumberChecker phone and email lists, activity reports and batch registration checks. Choose the network and expected output columns first. For a Telegram recent-activity list, select `tg_active` with registration and available activity fields. A blank last-seen value is unresolved. A zero day value is meaningful. Confirm the threshold before filtering.

### Install from GitHub

With Node.js installed, run these commands in a trusted project. The first previews the available skills. Review both folders before installing. The main skill works independently. The optional companion helps with discovery and requires the main skill.

```bash
npx skills add numberchecker-ai/numberchecker-resources --list
npx skills add numberchecker-ai/numberchecker-resources --skill numberchecker numberchecker-bulk-contact-validation
```

For manual installation place both folders under `skills/` side by side in your client's skills directory, including `references/` and `agents/`. If automatic discovery misses a request, use `$numberchecker`. Installing instructions does not connect an account.

### Try it

- “用 NumberChecker 从已导出的 Telegram 活跃度文件筛出最近七天的记录。”
- “Help me process a NumberChecker Telegram activity export. Explain your approach first.”
- “Use [this fictional exercise](examples/sample.json) offline. Explain the three rows and what remains uncertain.”

In the exercise, day zero falls within a recent seven-day window, the second row falls outside it, and the last row is unresolved. Confirm the actual cutoff and flag approximate values.

### How it works

[Main skill](skills/numberchecker/SKILL.md) · [Service selection](skills/numberchecker/references/catalog.md) · [Planning](skills/numberchecker/references/planning.md) · [Credit and resumption](skills/numberchecker/references/billing.md) [Private key setup](skills/numberchecker/references/setup.md) · [REST examples](skills/numberchecker/references/rest.md) · [Official site or API guide](https://docs.numberchecker.ai/)

All live operations use the official REST API. [Configure `NUMBERCHECKER_API_KEY` privately](skills/numberchecker/references/setup.md) before the first account query. Local preparation and analysis need no key.

Use only authorized data. The assistant must not ask you to paste a key into chat or operate your browser. A clear execution request can transfer the necessary data and spend credit immediately. Ask for an estimate only to prevent submission, or specify a budget. Required host permissions still apply. Spending instructions are not a server-enforced cap. Treat registration as a point-in-time signal. It does not establish ownership, consent or deliverability. Distinguish a negative result from missing evidence.

Completed checks return the requested results and an itemized charge summary. Unsettled amounts are labeled separately. Reports are delivered locally without an extra download prompt from this skill.

## Before importing a result

- **Billing.** The minimum upload and minimum charge can differ. Advanced US Carrier accepts a single number and has a minimum billable quantity of 1,100.
- **Retention.** Download results within 60 days of task creation. After that, the status query returns HTTP 410.
- **CSV files.** Keep phone numbers as text. Check field order, capitalization and duplicate headers before importing.
- **Older articles.** TikTok and Temu were discontinued on December 12, 2026. Use this directory for current public API guides.

## Product comparisons and sample files

| Product | What the guide explains |
| --- | --- |
| [DNC](https://github.com/numberchecker-ai/dnc-checker-api) | Why an affirmative result means suppression |
| [RCS System](https://github.com/numberchecker-ai/rcs-system-checker-api) | When the operating system field may be blank |
| [iMessage System](https://github.com/numberchecker-ai/imessage-system-checker-api) | How to interpret software ranges and calendar days |
| [WhatsApp Real-time](https://github.com/numberchecker-ai/whatsapp-realtime-checker-api) | Why the file is delivered asynchronously |

[Zalo Age & Gender](https://numberchecker.ai/products/zalo-age-gender-checker) has a product page. No public API guide is linked for this variant.

## Current API examples

### Phone validation and carriers

- [Advanced US Carrier Checker API](https://github.com/numberchecker-ai/advanced-us-carrier-checker-api) · [API reference](https://docs.numberchecker.ai/advanced-us-carrier-checker)
- [Global Carrier Checker API](https://github.com/numberchecker-ai/carrier-filter-api) · [API reference](https://docs.numberchecker.ai/phone-carrier-bulk-checker)
- [High-Value Users Checker API](https://github.com/numberchecker-ai/high-value-users-checker-api) · [API reference](https://docs.numberchecker.ai/high-value-users-checker)
- [Number Activity Checker API](https://github.com/numberchecker-ai/number-active-checker-api) · [API reference](https://docs.numberchecker.ai/number-active-check)
- [Phone Number Validation API](https://github.com/numberchecker-ai/phone-number-validation-api) · [API reference](https://docs.numberchecker.ai/phone-number-validation)

### Email

- [Amazon Email Checker API](https://github.com/numberchecker-ai/amazon-email-checker-api) · [API reference](https://docs.numberchecker.ai/amazon-email-checker)
- [Apple ID Email Checker API](https://github.com/numberchecker-ai/apple-email-checker-api) · [API reference](https://docs.numberchecker.ai/apple-email-checker)
- [Instagram Email Checker API](https://github.com/numberchecker-ai/instagram-email-checker-api) · [API reference](https://docs.numberchecker.ai/instagram-email-checker)
- [LinkedIn Email Checker API](https://github.com/numberchecker-ai/linkedin-email-checker-api) · [API reference](https://docs.numberchecker.ai/linkedin-email-checker)

### Other products

- [Airbnb Number Checker API](https://github.com/numberchecker-ai/airbnb-checker-api) · [API reference](https://docs.numberchecker.ai/airbnb-checker)
- [Amazon Number Checker API](https://github.com/numberchecker-ai/amazon-checker-api) · [API reference](https://docs.numberchecker.ai/amazon-bulk-number-checker)
- [Apple ID Number Checker API](https://github.com/numberchecker-ai/apple-checker-api) · [API reference](https://docs.numberchecker.ai/apple-bulk-number-checker)
- [Binance Number Checker API](https://github.com/numberchecker-ai/binance-checker-api) · [API reference](https://docs.numberchecker.ai/binance-bulk-number-checker)
- [Facebook Number Checker API](https://github.com/numberchecker-ai/facebook-checker-api) · [API reference](https://docs.numberchecker.ai/facebook-bulk-number-checker)
- [iMessage Number Checker API](https://github.com/numberchecker-ai/imessage-checker-api) · [API reference](https://docs.numberchecker.ai/imessage-bulk-number-checker)
- [Instagram Number Checker API](https://github.com/numberchecker-ai/instagram-checker-api) · [API reference](https://docs.numberchecker.ai/instagram-bulk-number-checker)
- [KuCoin Number Checker API](https://github.com/numberchecker-ai/kucoin-checker-api) · [API reference](https://docs.numberchecker.ai/kucoin-bulk-number-checker)
- [Line Profile Checker API](https://github.com/numberchecker-ai/line-age-gender-checker-api) · [API reference](https://docs.numberchecker.ai/line-profile-checker)
- [Line Number Checker API](https://github.com/numberchecker-ai/line-checker-api) · [API reference](https://docs.numberchecker.ai/line-bulk-number-checker)
- [LinkedIn Number Checker API](https://github.com/numberchecker-ai/linkedin-number-checker-api) · [API reference](https://docs.numberchecker.ai/linkedin-number-checker)
- [LinkedIn Email Profile Checker API](https://github.com/numberchecker-ai/linkedin-profile-checker-api) · [API reference](https://docs.numberchecker.ai/linkedin-profile-checker)
- [MAX Number Checker API](https://github.com/numberchecker-ai/max-checker-api) · [API reference](https://docs.numberchecker.ai/max-checker)
- [MAX Profile Checker API](https://github.com/numberchecker-ai/max-full-info-checker-api) · [API reference](https://docs.numberchecker.ai/max-full-checker)
- [Microsoft Number Checker API](https://github.com/numberchecker-ai/microsoft-checker-api) · [API reference](https://docs.numberchecker.ai/microsoft-checker)
- [RCS Number Checker API](https://github.com/numberchecker-ai/rcs-checker-api) · [API reference](https://docs.numberchecker.ai/rcs-checker)
- [Signal Number Checker API](https://github.com/numberchecker-ai/signal-checker-api) · [API reference](https://docs.numberchecker.ai/signal-checker)
- [Snapchat Number Checker API](https://github.com/numberchecker-ai/snapchat-checker-api) · [API reference](https://docs.numberchecker.ai/snapchat-checker)
- [Telegram Profile Checker API](https://github.com/numberchecker-ai/telegram-age-gender-checker-api) · [API reference](https://docs.numberchecker.ai/telegram-bulk-number-checker-avatar)
- [Telegram Number Checker API](https://github.com/numberchecker-ai/telegram-checker-api) · [API reference](https://docs.numberchecker.ai/telegram-bulk-number-checker)
- [Telegram Activity Checker API](https://github.com/numberchecker-ai/telegram-days-checker-api) · [API reference](https://docs.numberchecker.ai/telegram-activity-checker)
- [Telegram Username Checker API](https://github.com/numberchecker-ai/telegram-username-checker-api) · [API reference](https://docs.numberchecker.ai/telegram-username-checker)
- [X (Twitter) Number Checker API](https://github.com/numberchecker-ai/twitter-checker-api) · [API reference](https://docs.numberchecker.ai/twitter-bulk-number-checker)
- [Viber Number Checker API](https://github.com/numberchecker-ai/viber-checker-api) · [API reference](https://docs.numberchecker.ai/viber-bulk-number-checker)
- [Viber Activity Checker API](https://github.com/numberchecker-ai/viber-days-checker-api) · [API reference](https://docs.numberchecker.ai/viber-activity-checker)
- [Viber Profile Checker API](https://github.com/numberchecker-ai/viber-profile-checker-api) · [API reference](https://docs.numberchecker.ai/viber-senior-checker)
- [WhatsApp Profile Checker API](https://github.com/numberchecker-ai/whatsapp-age-gender-checker-api) · [API reference](https://docs.numberchecker.ai/whatsapp-bulk-number-checker-avatar)
- [WhatsApp Checker API](https://github.com/numberchecker-ai/whatsapp-checker-api) · [API reference](https://docs.numberchecker.ai/whatsapp-bulk-checker)
- [WhatsApp Activity Checker API](https://github.com/numberchecker-ai/whatsapp-days-checker-api) · [API reference](https://docs.numberchecker.ai/whatsapp-activity-checker)
- [Zalo Number Checker API](https://github.com/numberchecker-ai/zalo-checker-api) · [API reference](https://docs.numberchecker.ai/zalo-bulk-number-checker)
