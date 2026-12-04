# Task 6 report

Student ID: S24073194
Variant: 2

## Part A — Who will leave?

1. Columns used, and every column left out with its reason:
   Used: age, tenure_months, monthly_fee_tg, data_used_gb, support_calls_90d, late_payments_12m, outages_90d, city, plan, contract. Left out: customer_id (only an ID) and days_since_last_login (leak: in train it was measured after the 90 days, so for leavers it counts the time after they left; in test it is unrelated to the other columns, AUC 0.51 vs 0.76 in train).
2. My estimate of precision at 10 %, and how I got it:
   About 0.54 (0.537 ± 0.047): 5-fold cross-validation repeated 5 times, share of real leavers in the top 10 % of each validation part. I trust it because the leak is removed and a classifier cannot tell train rows from test rows (AUC 0.508).
3. One limit of my model:
   It learned from customers of 1 June and is used on customers of 1 September, so a seasonal change in behaviour would lower the quality.

## Part B — Customer types, and records to check

1. What I did to the columns before clustering, and why:
   I standardized data_gb, voice_min, roaming_days and topups_per_month (z-score), because the units differ and clustering uses distances. I dropped customer_id and account_number (IDs) and monthly_spend_tg, which is almost a formula of the usage (R² 0.99) and is the broken column in the wrong rows.
2. How I chose the number of groups, and one line per group:
   K = 4: best silhouette (0.535), lowest BIC, and K-Means and Ward agree (ARI 0.97 and 1.0). Groups: 0 light users (277 customers, 4 GB, 122 min); 1 voice-heavy (601, 896 min); 2 roamers (387, 9 roaming days); 3 data-heavy (695, 41 GB).
3. How I decided which records are suspicious:
   I fitted the charge from the usage (trimmed least squares) and took the rows whose charge does not fit. Exactly 40 rows are more than 10 standard deviations off, the next one is at 3.3. Isolation Forest finds none of them.

## Part C — Support messages

1. My estimate of macro-F1, and how I got it:
   About 0.83 (0.833 ± 0.004): 5-fold cross-validation repeated 5 times, with the reference line removed and identical texts kept in one fold. With the line it is 0.986, but this is fake: the desk code gives the topic in train (99 %) and has no link with the text in test.
2. The words my model relies on most for each topic, and what that told me:
   account: number, registered, mistake, profile, address; billing: payment, month, refund, charged, fee; device: router, sim, modem, phone, hotspot; network: keeps, down, website, reach, signal. These are words a human operator would use, so the model reads the problem and not a shortcut.