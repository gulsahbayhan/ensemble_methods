# Bingely subscribers: data dictionary

`bingely_subscribers.csv`: **5,000 subscribers, 14 columns**, no missing values. 18.1% of subscribers cancelled the following month.

> **Synthetic data.** Bingely is a fictional streaming service. The data was generated for this course to behave like real subscription data (cancelling depends on viewing activity, payment problems, price changes, promotions and tenure, often in combination). Don't draw conclusions about real streaming services from it.

| Column | Type | Meaning |
|---|---|---|
| `subscriber_id` | id | Subscriber number |
| `plan` | category | `Basic`, `Standard`, `Premium` |
| `months_subscribed` | number | Months since sign-up (1–72) |
| `joined_via_promo` | 0/1 | Signed up with a free-trial or discount promo |
| `profiles` | number | Viewer profiles on the account (1–5) |
| `devices` | number | Devices used last month (1–4) |
| `hours_watched_last_month` | number | Viewing hours last month |
| `days_since_last_watch` | number | Days since the subscriber last pressed *Play* |
| `finished_a_series` | 0/1 | Finished watching a series last month |
| `price_increase_notice` | 0/1 | Received a price-increase email last month |
| `payment_failed` | 0/1 | The last card payment failed |
| `support_tickets` | number | Support contacts last month |
| `fav_genre` | category | Most-watched genre: `Drama`, `Comedy`, `Documentary`, `Kids`, `Sci-Fi`, `True Crime` |
| **`cancelled`** | 0/1 | **Target.** 1 = cancelled the subscription the following month |
