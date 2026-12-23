# Test report — Mollie Incasso 1.0.3

[Nederlands](TESTING.md) · **English**

Run locally on October 13 and 14, 2026: PHP 8.2.29, WordPress 6.8.1, existing Docker MySQL/InnoDB. No live money, real direct debits or real customer emails were used. This report is not a production certification.

## What was actually checked

`tests/integration.php`: **88 assertions passed** with isolated InnoDB tables, a fake Mollie gateway and intercepted `wp_mail`.

- Exactly EUR 0.01, iDEAL, first, customerId and own metadata; submitting the form twice gives one Customer and one first Payment.
- The same unconfirmed email address gets a separate Customer. Returning before the webhook activates nothing.
- A failed first payment and a pending/invalid mandate block direct debits. A valid mandate after a verified payment activates consent.
- Duplicate payment/mandate checks send the same consent confirmation only once.
- One business reference gives one order; a deviating repeat is refused. Repeated confirmation does not create an extra order.
- An order waits until the pre-notification has been accepted. For manual execution, the time in the database was moved forward to simulate the future date; the test does not wait for days.
- A timeout after mock submission followed by API reconciliation gives one payment. Outside the idempotency period, creating it again is blocked.
- An overlapping order via **two database connections**, where the second one calls during the create, is excluded by the database lock. After completion one recurring Payment remains.
- A failed direct debit/error code and a later chargeback stay visible separately, also with payment status paid.
- Mollie Subscription with a future date and maximum; an unknown new payment is linked correctly on subscriptionId/customerId.
- A subscription payment that arrives before the subscription is stored locally is not thrown away; after timeout reconciliation it is linked without a second subscription.
- A failed external cancel/revoke leaves stop_pending/revoking in place and blocks new direct debits. It is then completed at Mollie. A stale stop cannot reactivate withdrawn consent.
- Withdrawal before the first payment and a paid webhook arriving later: no reactivation; the mandate created later is revoked.
- Another active external subscription on the same mandate protects that mandate and keeps local direct debits blocked.
- Webhooks only get 200 after durable storage; duplicate events coalesce. A new event generation during a running job stays pending.
- Hashed tokens, expired token, wrong environment, missing access, incorrect customer reference, CSRF and test/live isolation.
- An admin POST without a user or with an incorrect nonce, a sign-up with a CSRF error and withdrawal via GET are actually refused before any external actions. A different site binding and a changed key fingerprint block execution.
- Checked: the plugin’s own main overview, the optional four-step setup wizard, the one-time unpublished draft page, and hiding the Action Scheduler message only on the plugin’s own screens.
- Migration to schema 2 keeps existing customer data and distinguishes case-sensitive Mollie IDs.
- Spreadsheet formulas in CSV neutralized; the privacy export contains related data; active/too recent records are kept on deletion.
- Consent is explicit and unticked by default; labels belong to input fields.

`tests/sdk.php`: **21 checks passed** with the actual **Mollie PHP SDK 3.15.0** and its own fake HTTP adapter.

- Methods, Customer create/iterator, Payment create/get/customer iterator, Mandate get/iterator/revoke, Subscription create/get/iterator/cancel.
- Valid yearly payload with `12 months`, future date, mandateId, directdebit and maximum number.
- Hydration/metadata, checkout extraction and discarding of the full bank account number.
- HTTP 404/422/429/503 are classified safely; a temporary create error keeps the financial outcome unknown.
- The three create requests carry their correct stored Idempotency-Key.
- The scoped and unscoped Mollie SDK load at the same time in one PHP process without a class conflict.

In addition: PHP syntax of the plugin’s own source and all bundled PHP code; ZIP structure and installation/activation without WooCommerce; visual check in Chrome on desktop (1440px) and mobile (390px), linked labels, steps, button height of at least 44px and no horizontal page overflow. Overview, the optional wizard, Customers and Settings were also checked at both widths: green sidebar, active navigation, own logo loaded, compact direct debit card and natural button width, subtle inputs and equal padding/line-height for primary and outline buttons. A render fixture does not use a real profile key and is not included in the ZIP. Server validation remains leading; browser controls are not direct debit security.

## Key storage 0.1.2

`tests/secrets.php`: **23 checks passed**: automatic WordPress encryption and normal reading, random nonce, detection of changed/damaged ciphertext, existing external key storage, adding/changing an external key later, blocking an invalid explicit encryption key, and automatic fallback with missing/example WordPress keys. Also: durable random file key, private file permissions, running it directly returns no key, simultaneous initialization yields one key, corrupt files are not overwritten, missing files are not regenerated on decryption, symlinks are refused and unavailable storage does not fall back to plaintext. No API calls or lasting settings; missing/unsafe salts are tested in separate PHP processes. Settings show a simple paste-and-save explanation with collapsible steps and optional server configuration.

## WooCommerce and automatic subscription start (0.2.0)

`tests/woocommerce.php`: **60 checks passed with classic order storage and the same 60 with HPOS**, with real WooCommerce **9.9.5** product/order CRUD, cart, gateway and the actual Store API Legacy processor. The Mollie gateway is simulated; all email is intercepted. No WooCommerce Subscriptions installed. The test’s own fixture products/orders are cleaned up exactly by ID; all plugin records are in temporary InnoDB tables and settings stay process-local.

Tested: several independent plans and products; idempotent product/wizard help; virtual product and verification price; separate cart; exclusion of regular gateways; the same consent text/hash in classic and Blocks checkout; missing consent/stale hash/deviating amount/gateway/changed identity block; one Customer and first Payment on repetition; a browser return is no proof of payment; WooCommerce order only paid after API status; a pending mandate blocks the subscription; one automatic Subscription with the right amount/interval/future date after an accepted pre-notification; Store API retries; order key/ownership check; timeout with reconciliation; no linking by email; standalone website route and yearly plan; failed verification; test/live isolation; cancellation before verification with a late webhook; privacy export/deletion of checkout data that is not linked yet. The normal WordPress bootstrap registers both the classic and the Blocks gateway and migrates the schema to 3.

Browser check at 1440px and 390px: classic checkout fields and the real React component of the Blocks integration show amount/installment/verification, unconfirmed consent and no page overflow. The Blocks component refuses without consent and, after confirmation, delivers the expected payment data to the server. The browser fixture uses a simulated Blocks event registry; this is not a full browser purchase via the real shop/Store API. That server route was tested separately with the real Legacy processor. The wizard and admin screens were also checked on desktop/mobile.

The hosted checkout with a real Mollie test key, webhook, email and cron has since been tested online (see “Online test and 0.3.1”). The exact source-site combination with Mollie Payments for WooCommerce 8.1.11/Flexible Shipping has not been tested separately. No full WooCommerce Subscriptions import, periodic WooCommerce order generation or general production suitability has been demonstrated.

## Reliability and scale (0.3.0)

Run locally on October 14, 2026 in the same Docker environment (PHP 8.2.29, WordPress 6.8.1, MySQL 8.0.32, WooCommerce 11.2.1; earlier reports incorrectly stated 9.9.5 here; that version now runs in CI). Result: `integration.php` **121**, `sdk.php` **22**, `secrets.php` **23**, `woocommerce.php` **68 classic and 68 HPOS** — all checks passed. (The SDK check on an unscoped SDK loaded alongside only runs if `mollie-incasso-build/vendor` is present.)

Newly tested:

- Urgent tasks (email, order, webhook) run before older periodic checks; one run works through several batches within the time budget.
- Periodic checks do not silently reset a failed task; a new event does.
- Maintenance: an active customer gets one mandate check per day at their own hour; abandoned or unpaid sign-ups are never polled for mandates, but their open verification is. With 200 active and 40 failed customers, one maintenance run queues at most one part of the day’s mandate checks.
- A routine mandate check does not queue unnecessary checkout/subscription tasks.
- A successful stop does not leave the customer on `stop_pending`; a subscription payment immediately queues a subscription synchronization.
- Email with an unknown outcome: resend it or, after checking, mark it as sent; after that it cannot be handled again.
- A failed direct debit and a chargeback each give one administrator alert without a personal customer link; dates in emails are readable.
- A monthly subscription refuses a pre-notification longer than 21 days; a yearly subscription accepts a longer agreed period.
- Return from iDEAL: a server-side check with Mollie activates the customer immediately with a paid verification and valid mandate.
- Rate limit IP: forwarded headers only behind trusted proxies (IPv4/IPv6 CIDR), spoofed values on the left ignored.
- A shortcode without a form cookie shows a start button instead of an unusable form.
- Reconciliation via the real SDK stops at resources older than the uncertain request and still finds the recent one.
- WooCommerce: stock reservation only cancels regular unpaid orders, not sign-up orders; cancelling while Mollie already reports the verification as paid leaves the consent in place and adds an order note.
- After review of PR #1: if Mollie cannot be reached during cancellation, the outcome is “unknown” and the consent is never withdrawn; a queue task checks again. If paid, the consent stays in place; if Mollie confirms it is unpaid, withdrawal follows. A started first payment without a stored result also counts as unknown. This test demonstrably fails on the earlier PR code.
- After review: a `CF-Connecting-IP` passed on by a trusted proxy is ignored unless that header is explicitly set, and even then only from trusted proxy addresses.
- CI explicitly creates the WooCommerce and HPOS order tables; the WooCommerce test stops immediately with a clear message if orders cannot be stored.

This round was local; the online test with a real Mollie test key follows below. Behavior at scale under real cron/hosting has not been measured.

## Online test and 0.3.1 (October 14, 2026)

The following worked on the online WooCommerce site (Mollie test key, real webhooks and email; three test orders): paid verification with immediate status “Active” on the thank-you page, real webhook, valid mandate, consent and pre-notification email (the consent email ended up in spam), failed verification → order Failed, abandoned payment stays open, cart rules and required consent. Mollie refused to create the subscription; the reason was not kept. 0.3.1 solves the points found: keep and show Mollie’s explanation on refusal, retry with a new start date, no pointless mandate check after a failed verification, update the status before the thank-you page, verification orders completed immediately and without “pay again” after failure, visible outcome of the method check, consent sentence shown once, readable frequency, Dutch task names and month names, organization as sender name and no messages from other plugins on the plugin’s own screens.

Locally: `integration.php` **133**, `sdk.php` **24**, `secrets.php` **23**, `woocommerce.php` **71 classic and 71 HPOS** — all checks passed. After installing 0.3.1, a new attempt gave Mollie’s reason: *“The 'method' and 'mandateId' parameters are mutually exclusive.”* 0.3.2 no longer sends a `method` along with a mandate (subscriptions and one-off direct debits); the simulated Mollie in the tests applies the same rule, so the old code now demonstrably fails. Locally: `integration.php` **134**, `sdk.php` **24**, `secrets.php` **23**, `woocommerce.php` **71 classic and 71 HPOS**.

## Deleting test data (0.3.3)

New button in Diagnostics. Tested: refused outside test mode, deletes all test records, leaves live records untouched. In addition: the thank-you page activates consent that is still waiting, even if the webhook had already completed the order (reproduced from the review of PR #2). Locally: `integration.php` **137**, `sdk.php` **24**, `secrets.php` **23**, `woocommerce.php` **73 classic and 73 HPOS**.

## Live as the default (0.4.0)

New installations start in live; the test phase is under Settings → Advanced. Tested: a fresh installation is live without a test phase; a site stored in test before 0.4 keeps the test phase, a live site does not; the first activation binds the site and stays live, a copied site falls back to test with the test phase visible; turning the test phase on makes test mode possible; turning the test phase off is refused as a whole as long as live has not been released; the live settings show no test key or environment switch; the setup wizard asks for the live key and shows the missing `wp-config.php` lines. Locally: `integration.php` **147**, `sdk.php` **24**, `secrets.php` **23**, `woocommerce.php` **73 classic and 73 HPOS**.

## Activating live, email advice and cron (0.5.0)

Live is activated in the plugin instead of via `wp-config.php`. Tested: no live without activation; a failed live method check changes nothing; a successful activation switches to live and allows live API use; an activation from another site or other path gives no release; the server brake `MOLLIE_INCASSO_ALLOW_LIVE=false` always blocks; disabling puts the site back in the test phase. The setup wizard offers Activate live without wp-config instructions. The test email to the administrator works and refuses an invalid address. After review of PR #3: live is only released after a successful read-only method check (during the check, live is demonstrably not released); a new live installation can turn on the test phase via the real form and save its settings before activation. Locally: `integration.php` **160**, `sdk.php` **26**, `secrets.php` **23**, `woocommerce.php` **73 classic and 73 HPOS**.

Admin screens (0.5.0): Settings, Diagnostics and the block “New direct debit or fixed subscription” under Customers are divided into collapsible themes with a status in the heading; a theme with a problem is open. Diagnostics starts with an overview of background tasks, email and Mollie. All admin screens render in the tests; checked visually at 1280px.

## What has been demonstrated online and what is still open

Demonstrated online (October 14–15, 2026, WooCommerce site, Mollie test key, real webhooks, email and cron): method check; paid, failed and expired €0.01 verification; immediate status on the thank-you page; valid mandate; consent, pre-notification and subscription emails; automatically created Mollie subscription (after the fix in 0.3.2); withdrawal via the personal link with the subscription cancelled and the mandate revoked; cart rules and required consent.

Not yet demonstrated:

1. A subscription installment actually generated by Mollie and a one-off test direct debit on the submission date (requires waiting until the start date).
2. Failure and chargeback of a direct debit, as far as the test environment can simulate that.
3. Stopping only a subscription (without withdrawing), a shared mandate and recovery after external errors in the real environment.
4. Email delivery is the responsibility of the website owner (SMTP with SPF/DKIM recommended; without it a confirmation ended up in spam). Diagnostics gives advice and a test email.
5. Behavior on a very quiet site without a server cron (not required; Diagnostics warns after three hours), cache/firewall settings and a safe staging copy.
6. Legal review of the consent text, SEPA terms and pre-notification period; also the language of the texts in an English-language shop.

Do not use live money for this acceptance. Only enable live separately after successful external tests and operational agreements.

## Online test and 1.0.0

Online on geertruida.net (test key, October 15 to 17, 2026): sign-up with a €0.01 verification payment via iDEAL and a real webhook, mandate, emails, automatic Mollie subscription and withdrawal via the status link have been proven. The one-off direct debit of €1 was sent to Mollie automatically on the planned day and accepted; the subscription is active at Mollie. Mollie never completes a test direct debit by itself (the status stays pending). That is why the test phase now offers **Choose test outcome** for a pending direct debit: it opens Mollie’s test page (`changePaymentState`), after which Mollie sends the webhook just as with a real direct debit. Tested: only in test mode, only for direct debits that are pending or paid (so that a chargeback can be simulated too), never for the verification payment, only to a mollie.com address. The real completion (paid, failed, chargeback) will be confirmed in the live pilot with a small amount.

English translation (`en_US` and `en_GB`) added, with a language choice under Settings → Advanced (automatic, Nederlands or English); automatic uses English for every English WordPress language, including a bare `en`. Locally: `integration.php` **171**, `sdk.php` **26**, `secrets.php` **23**, `woocommerce.php` **73 classic and 73 HPOS**.

## 1.0.1: live key and Activate live

Found on geertruida.net: anyone who entered the live key in the test phase and chose live at the same time got a refusal in which the key was not kept; Activate live then asked for a key that was not there. Solved: Save always keeps the key and holds the current mode until live has been activated (with a clear message and the live block open), and Activate live asks for the live key itself if it is still missing, so that entering, confirming and activating is one step.

Setup wizard: besides a fixed subscription, step 3 now also offers a plan for **one-off direct debits** (you start each direct debit yourself, up to a maximum each time; Mollie collects via the mandate). A plan for one-off direct debits has no frequency: it is not in the setup wizard, not in the plan form (frequency, number of installments, automatic start and fixed period only appear for a fixed subscription) and not in the agreement text for the customer. Tested: the wizard creates a one-off plan with a maximum amount, without a frequency and without automatic start, and refuses one without a consent text; a fixed subscription keeps its frequency; checked in Chrome that the fields and example texts change along with the chosen type. Locally: `integration.php` **175**, `sdk.php` **26**, `secrets.php` **23**, `woocommerce.php` **75 classic and 75 HPOS**.

## 1.0.2: collection run, mandate import, pre-notification and default amount

Reason: an association that currently collects from 10 to 15 members via ING (without a fixed day, a table with name, IBAN, amount, mandate date and description) and does not want members to sign up again. Tested:
- **Default amount** per plan for one-off direct debits; higher than the maximum is refused; a fixed subscription has none.
- **Pre-notification** adjustable in the setup wizard (at least 1 day); deviating from 14 days only with the box ticked that says it is in the agreement; an empty field stays 14 days.
- **Import**: IBAN check digits; a CSV with Dutch headings, `;` and day-month-year is recognized; missing columns are refused; an imported customer is active with a Mollie mandate with IBAN, signature date and reference, without a verification payment; the full IBAN is nowhere locally; welcome email with an explanation; a double import does not create a second mandate; an invalid IBAN or a date in the future is refused; a mandate refused by Mollie never makes the customer collectable and can be retried; the real SDK request for a mandate is sent with an idempotency key and the account number is masked.
- **Collection run**: one order with a pre-notification per customer; an amount above the maximum is refused and reported per customer; submitting the same form twice schedules nothing twice; refused without a ticked customer.
- The Subscriptions page explains that one-off direct debits are not listed there and never run by themselves.
- **Shop sign-up for one-off direct debits**: a product can now also be linked to a plan for one-off direct debits (price display: mandate up to the maximum per direct debit). The customer pays €0.01 and then has a valid mandate; a subscription never starts. A fixed subscription without automatic start is still refused.
- **Found by the customer**: creating a fixed subscription in Settings did nothing. Cause: the hidden field Default amount was required, so the browser silently held back the form. Solved: the field is optional and hidden fields are disabled (also in the setup wizard); in Chrome on localhost a fixed subscription and a one-off plan were created and both appear with the WooCommerce product. Dropdowns now show name, type and amount, so that plans with the same name can be told apart.
- **Editing and deleting plans**: Edit creates a new version (existing customers keep the version they accepted); shortcodes and shop products of an older version automatically use the latest one; products are moved along so that saving again never unlinks them. Delete removes an unused plan; a plan in use is archived and can be activated again. In Chrome on localhost a plan was edited (maximum from €60 to €150, version 2) and an unused one deleted.
- **Found in the first live sign-up**: for iDEAL, Mollie live returned a direct iDEAL payment page instead of a mollie.com link; the plugin refused it (`invalid_checkout_url`) with only a general message. Solved: official iDEAL addresses (`ideal.nl`) are allowed, another domain is still refused and is shown in the error line. In addition: every unknown error code is in the message, a payment that exists at Mollie but is refused here is visibly blocked with what Mollie returned (without personal data), and the WooCommerce order gets a note with the reason.
- **Stricter test runner**: a suite only counts as passed if it reaches its closing line `RESULT` (locally and in CI). Reason: a render without an administrator stopped via `wp_die()` with exit code 0 and appeared to have passed.

Locally: `integration.php` **208**, `sdk.php` **27**, `secrets.php` **23**, `woocommerce.php` **80 classic and 80 HPOS**.

## 1.0.3: header row when importing

Found during the first real import (geertruida.net): a CSV with the header row `name,email,IBAN,date` was refused, because `date` was not recognized as the date column, even though the English screen itself calls the column that. Solved: common Dutch and English headings are recognized (ignoring capitals, spaces, hyphens or accents), and if a column is missing the message says which column was not found and which header row is in the file. Tested with exactly that header row (with fake data). Also: the agreement text of an imported customer no longer mentions a €0.01 verification payment (the customer never made one). **Deleting customers**: a customer whose consent has been withdrawn can be deleted under Customers, with all their data in the plugin. Refused as long as the consent has not been withdrawn, there is an open or uncertain payment, or a mandate or subscription is still running at Mollie; a customer with paid direct debits is kept until the end of the retention period. Tested: active refused, open payment refused, failed sign-up without a payment fully deleted, customer with a paid direct debit kept. Locally: `integration.php` **216**, `sdk.php` **27**, `secrets.php` **23**, `woocommerce.php` **80 classic and 80 HPOS**.
