# NumberChecker.AI prices and limits

[Official prices](https://numberchecker.ai/pricing) · [API documentation](https://docs.numberchecker.ai/) · [Funding and resumption](billing.md)

Use the public rates for requested estimates and internal planning. Prices are static and account terms may differ. Distinguish known upload restrictions from billing floors. For an explicit cap or price condition, verify that the entire requested operation fits, including any minimums. If unable to establish that, pause and explain once. For an uncapped, explicit execution request proceed at the configured account rate without requiring a quote, screenshot, currency conversion or separate payment confirmation. Never run a paid price probe.

## Rates and minimums

Prices are USD per 10,000 billable records. Divide by 10,000 for one unit. The pricing unit is not a required order size. The balance API reports credits. Confirm their USD value and any rounding or minimum before comparing funds. For example, 2,000 ordinary WhatsApp checks at $0.70 per 10,000 give $0.14 before any applicable minimum or adjustment.

| Task code or website label | USD / 10,000 | USD / record |
| --- | ---: | ---: |
| `tg` | 0.90 | 0.00009 |
| `tg_active` | 2.90 | 0.00029 |
| `tg_avatar` | 3.90 | 0.00039 |
| `ws` | 0.70 | 0.00007 |
| `ws_advanced` | 1.00 | 0.0001 |
| `ws_business` | 1.20 | 0.00012 |
| `ws_active` | 1.20 | 0.00012 |
| `ws_avatar` | 5.20 | 0.00052 |
| `phoneCheck` | 1.50 | 0.00015 |
| `active_check` | 4.50 | 0.00045 |
| `high_value_users` | 5.50 | 0.00055 |
| `viber` | 0.25 | 0.000025 |
| `viber_active` | 2.50 | 0.00025 |
| `viber_senior` | 9.00 | 0.0009 |
| `imessage` | 2.00 | 0.0002 |
| `imessage_system` | 5.00 | 0.0005 |
| `rcs` | 1.50 | 0.00015 |
| `rcs_system` | 2.50 | 0.00025 |
| `globalCarrier` | 1.50 | 0.00015 |
| `apple` | 1.50 | 0.00015 |
| `apple_email` | 1.50 | 0.00015 |
| `facebook` | 0.30 | 0.00003 |
| `amazon` | 1.50 | 0.00015 |
| `amazon_email` | 1.50 | 0.00015 |
| `instagram` | 1.00 | 0.0001 |
| `instagram_email` | 0.30 | 0.00003 |
| `max` | 10.00 | 0.001 |
| `max_full` | 20.00 | 0.002 |
| Website only · Netflix-phone | 10.00 | 0.001 |
| Website only · Netflix-email | 10.00 | 0.001 |
| Website only · PayPal-phone | 15.00 | 0.0015 |
| Website only · PayPal-email | 10.00 | 0.001 |
| `line` | 1.50 | 0.00015 |
| `line_senior` | 6.00 | 0.0006 |
| `linkedin_phone` | 4.00 | 0.0004 |
| `linkedin` | 0.30 | 0.00003 |
| `linkedin_profile` | 3.00 | 0.0003 |
| `zalo` | 2.00 | 0.0002 |
| `us_carrier_premium` | 15.00 | 0.0015 |
| `dnc` | 8.00 | 0.0008 |
| Website only · Email-deliverability | 5.00 | 0.0005 |
| `signal` | 1.50 | 0.00015 |
| `twitter` | 0.90 | 0.00009 |
| `tiktok` | 10.00 | 0.001 |
| `microsoft` | 0.90 | 0.00009 |
| `snapchat` | 8.00 | 0.0008 |
| `airbnb` | 2.00 | 0.0002 |

The public list does not establish a rate for `Binance`, `binance_email`, `Kucoin`, `kucoin_email`, `pinterest_email`, `weex_email`, `tg_username`, `instagram_profile`, `facebook_profile` or `linkedin_username`. For quotes label unknown amounts. If a cap applies verify the account price and floor before submitting. Do not send a website label as a code.

## Task constraints

Distinguish rejection below an input threshold from charging a minimum on an accepted task. Confirm the current minimum for the selected code. Never pad a file, combine countries or assume missing limits are zero. Use the public overview limit of 1,000,000 entries per task conservatively when a specific guide lists a higher limit. Use necessary splits only and respect explicit limits across the entire list.

- Upload thresholds apply to `imessage_system` and `rcs_system` (1,000 numbers each) and `linkedin_phone` (2,000 valid US or Indian entries).
- Billing floors apply to `us_carrier_premium` (1,100, one accepted for upload), `dnc` (500), `twitter` (500) and `facebook_profile` (500). For example, a 100-entry advanced US carrier file is billed on 1,100 units at $15 per 10,000, or $1.65.
- Check the linked [product guides](catalog.md) for the applicable input, region and task-specific limits.

## Trial

[The official homepage](https://numberchecker.ai/) invites users to contact support for 1,000 free test checks. Confirm the eligible task types, API coverage and minimums. The free website demo does not establish account credit. The user signs up and contacts official support personally. Verify eligibility, expiry and applicable products before deducting any trial credit. An offer is not an available balance.
