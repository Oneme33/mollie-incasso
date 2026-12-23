# Mollie Incasso — version 1.0.3

[Nederlands](README.md) · **English**

Standalone WordPress plugin for SEPA direct debit (“incasso” in Dutch), for one organization and one Mollie profile. Dutch, translatable interface with an English translation; works on its own, with an optional WooCommerce checkout; no WooCommerce Subscriptions or external subscription service needed. First iDEAL payment: **€0.01**, explicitly `sequenceType=first` on a new, locally linked Mollie Customer. Only a paid verification request and a valid `directdebit` mandate activate consent. The cent stays with the organization, is not a subscription period, and is not silently offset or refunded.

## Requirements and assumptions

- WordPress **6.5+**, PHP **8.2+**, extensions curl, json and openssl, MySQL 5.7+/MariaDB 10.5+ with InnoDB, utf8mb4 and named locks. PHP 8.2.29 and WordPress 6.8.1 have been tested locally. Zip/Composer are only needed for the build.
- A Mollie profile with iDEAL for first payments and SEPA Direct Debit for recurring payments. Use **Mollie Incasso → Diagnostics → Check available iDEAL and direct debit methods**. The plugin also checks which methods are really available at sign-up and when an order is prepared.
- EUR, Dutch customers, one organization. The plan belongs to the same organization and the same Mollie profile. Financial orders stay linked to the plan version that was accepted. Editing a plan creates a new version; it does not change existing consent.
- Works on one WordPress site; no network-wide multisite activation. The database, hosting clock and cron must work reliably. Database records and times are UTC; scheduled direct debit dates use Europe/Amsterdam.
- Full bank details are not stored locally. The SDK may receive them from Mollie; the gateway only keeps a masked indication of the last four characters.
- Signing up again with the same **unconfirmed email address** creates a separate local customer and Customer. Only repeating the same bound sign-up session reuses that Customer. An email address is no proof of ownership.

## Installation

1. Upload `mollie-incasso-1.0.3.zip` via **Plugins → Add New Plugin → Upload Plugin**. For an update, choose to replace the existing plugin; there is no need to delete it.
2. Open **Mollie Incasso → Setup wizard**. Step 1: organization and contact details. Step 2: paste your `live_…` API key from Mollie Dashboard → Developers → API keys and click **Activate live** (the plugin first checks with Mollie whether iDEAL and SEPA direct debit are available live). **Want to test without risk first?** Turn on **Settings → Advanced → Use test phase**; you can then use a `test_…` key, switch to test mode and delete test data.
3. Step 3: give the first subscription a name (for example “GCC ongoing subscription”), an amount and month/quarter/year. Check the visible example text of the direct debit agreement and adjust it. The wizard selects automatic start with 14 days of pre-notification. You can add several subscriptions; existing agreements stay linked to their own version.
4. Step 4: choose **sign-up on a regular page** or **via a WooCommerce product**. For a page you can copy the shortcode or create a draft page. For the shop you can prepare a simple virtual product as a draft for each plan. Clicking again opens the same page/product. Check the draft and publish it afterwards.
5. Preferably test the chosen route in the test phase first, on HTTPS with your own Mollie test key, including payment, mandate, webhooks, email, cron and subscription. Then delete the test data and turn the test phase off. The wizard is optional: advanced plans and one-off direct debits remain available via Settings. The wizard does not publish anything.

### Sign-up via WooCommerce

WooCommerce is only needed if you choose the shop route. WooCommerce Subscriptions and the official Mollie payment plugin are not required for this. Mollie Incasso provides its **own, isolated iDEAL sign-up gateway** that uses the Mollie key you already set. Other shop products can keep using their existing payment methods. Both routes create fresh local customers and Mollie Customers; an existing mandate is never taken over on the basis of an email address alone.

- The virtual product shows the subscription amount/frequency plus the separate €0.01 verification. The cart charges only €0.01: no first subscription period, silent offsetting or refund. The server corrects the verification price and refuses deviating order totals, VAT, shipping, coupon codes/surcharges or a mixed cart.
- One subscription sign-up per order, quantity one; the customer checks out regular products and other subscriptions separately. Several different plans with their own products are supported. Combining several contracts in one checkout/mandate is outside this version.
- The checkout shows the direct debit agreement, the amount, the frequency, how to cancel, and an explicit consent box that is not ticked. One checkout is enough; no second sign-up form. A regular iDEAL product payment or the product name alone does not prove a mandate. The plugin’s own gateway makes the required `first` payment on the right Customer; an API check and a valid directdebit mandate are required.
- Supports the classic checkout and Checkout Blocks (official Payment Method Type + legacy Store API processing), with WooCommerce object getters/CRUD for classic storage and HPOS. The payment method only appears for linked sign-up products. You can link your own product under Product data → General, with separate test and live plans; use a simple virtual product. Test and live links never replace each other.
- A durable `checkouts` link with a unique WooCommerce order ID prevents duplicate registration on retries. Amount, identity, plan version and consent are checked on the server. An uncertain API outcome goes to the status page and the local queue; the customer is not asked to place a second order. If a payment is still open, that page shows the verified Mollie checkout link.
- A paid verification order goes straight to **Completed** (there is nothing to ship). When the customer returns to the thank-you page, the plugin first checks with Mollie, so that WooCommerce shows the right status or its “payment failed” text. A failed verification order does not offer “pay again”; the customer places a new order, which starts a new sign-up.
- If Mollie refuses to create a subscription, Mollie’s explanation (field and reason, without personal data) is shown with the order under Direct debits, with the button **Retry with new start date**; the customer then receives a new pre-notification.
- WooCommerce does not automatically cancel unpaid sign-up orders of this gateway (stock reservation), so a delayed webhook or cron run never withdraws a paid sign-up. When an order is cancelled by hand, the plugin first checks with Mollie whether the €0.01 was paid after all; if so, the consent stays in place and an order note is added.
- The WooCommerce order is only reported as paid after a payment status verified via Mollie. Consent/mandate can still be pending at that point. A cancelled unpaid sign-up blocks the consent and schedules revocation; a later payment notification no longer starts a subscription. Cancelling a verification order that was already paid does not cancel the running subscription: use Mollie Incasso for that.
- Fixed subscriptions with `auto_start` are prepared and confirmed automatically after a valid mandate, with one fixed business order reference. The first direct debit date lies safely after the agreed pre-notification; the mail server must have accepted the first pre-notification before the Subscription is created. Mollie then schedules the installments. The same automatic start works via the regular website form. Existing plans without this option do not change.
- **Follow-up payments appear in Mollie Incasso and Mollie.** No periodic WooCommerce orders, invoices, shipping orders or Memberships rights are generated. This replaces the fixed direct debit subscription described here, not all product/shipping/discount/proration features of WooCommerce Subscriptions. Existing running WooCommerce subscriptions are not migrated automatically.

A WooCommerce or Mollie update can affect how the integration behaves. Tested locally with WooCommerce 9.9.5; the plugin’s own checkout does not need any Mollie Payments for WooCommerce code. The exact combination with the stated 8.1.11, Flexible Shipping and other source-site plugins has not been tested on that hosting. Make a backup and use test mode first.

The admin area has a subtle green sidebar with its own logo, native dropdowns with a green arrow and a compact card for new direct debits. The plugin provides a standalone sign-up form and a personal status page with a modern, mobile design. CSS is only loaded on the plugin’s own forms, status pages and admin screens. There are no external fonts, frontend API keys or heavy JavaScript dependencies. Only the optional WooCommerce Blocks checkout uses a small script with the existing WordPress/WooCommerce React runtime.

### Secrets via settings

**Normal use: no server work needed.** Copy the test API key from Mollie Dashboard → Developers → API keys. Paste it under Settings or in the Setup wizard and save. Then check the payment methods with the check button. The plugin encrypts the key automatically with a key derived from the existing `AUTH_KEY`, `SECURE_AUTH_KEY`, `AUTH_SALT` and `SECURE_AUTH_SALT` in `wp-config.php`. If these four configuration keys are not usable, the plugin automatically creates its own random 32-byte key in `wp-content/.mollie-incasso-keys/site-….php`. You do not have to create anything by hand. The plugin does not change `wp-config.php`. The folder is private (0700) and the file is 0600 on Unix; running the PHP file directly stops immediately with HTTP 404 and does not return a key. The file is read as text, not loaded as code. Exclusive creation and locks prevent simultaneous requests from overwriting an existing key. Unreadable/corrupt key files are never silently replaced; with insufficient write permissions, storage stays blocked with a specific message.

**Optional for administrators:** setting API keys directly via a constant/environment variable remains possible and takes precedence. A separate base64-encoded 32-byte `MOLLIE_INCASSO_ENCRYPTION_KEY` outside the database also remains supported. This extra encryption key is not needed for normal use. New storage uses this key when it is set; existing keys encrypted with it remain readable. Keep it outside the database and back it up securely.

Storage uses AES-256-GCM. The markers `wp1:` and `file1:` distinguish WordPress encryption and file encryption from the existing external encryption, so that setting an extra encryption key later does not break existing storage. Keep `wp-config.php` and, if created, the whole folder `wp-content/.mollie-incasso-keys` safe in your backups. The automatic folder is outside the plugin folder and is not removed on updates, deactivation or uninstall. PHP must be processed normally on the hosting; treat the key folder as a server secret, keep it out of public downloads/backup archives and keep it when you move the site. The file name depends on the server path and site ID: set the API key again at the new location or have your administrator migrate the key in a controlled way. The automatic key does not contain a Mollie API key and is never bundled in the ZIP or Git. If the WordPress security keys have changed, the API key must be entered again or the original configuration restored; external encryption requires the original external key. A database copy alone does not contain the decryption key; someone with access to both configuration and database can decrypt the API key. No keys are generated in the database. Settings options are not autoloaded. The key field stays empty/masked when read. Access: `manage_options`; payment management: the plugin’s own capability `manage_mollie_incasso`, by default administrators only.

## Flows and operation

### Consent

The customer sees the organization, purpose, amount/calculation method, frequency/occasion, pre-notification period, how to withdraw, and what happens to the cent. Explicit consent is required and never ticked in advance. The full text, version, plan and time are recorded. Browser fields cannot replace an amount or plan: a token stored on the server binds the form to the plan and the browser cookie. A changed disclosure requires a new form.

The form creates the Customer and the €0.01 first payment with customerId, metadata, iDEAL, redirect and webhook. Only the HTTPS checkout URL returned by Mollie is used. Returning does not prove payment, but it is the moment to fetch the payment from Mollie on the server: the status page and the WooCommerce thank-you page do that directly (limited per customer) and refresh automatically while the sign-up is pending. Webhook/queue/API checks update the stored status; with a pending mandate, direct debits stay blocked. An arbitrary one-cent bank transfer activates nothing.

If the shortcode is not in the page content itself (page builders, FSE templates, widgets), the security cookie cannot be set in advance. The form then first shows an **Open sign-up form** button that sets the cookie and returns; a form without browser binding is never shown.

### One-off direct debit

Under Customers, the administrator chooses the customer and accepted plan, a positive EUR amount within the agreed maximum, a purpose/description and a future submission date. The confirmation page shows the immutable stored order. A pre-notification only follows after confirmation. On the submission date the plugin checks consent and mandate again and creates one Mollie recurring/directdebit Payment with customerId and mandateId. The status starts as pending; created does not mean paid.

A one-off direct debit never runs by itself: the administrator always starts it. A plan for one-off direct debits has no frequency, but it does have a maximum per direct debit, an optional **default amount** and its own pre-notification period (14 days by default; shorter, at least 1 day, only if the agreement with the customer says so).

Plans can be **edited** (Settings → Plans → Edit): this creates a new version; customers who already gave consent keep their version, while new sign-ups, shortcodes and shop products use the new one. **Delete** removes an unused plan; a plan in use is archived (no new sign-ups, existing agreements keep working) and can be activated again.

### Collection run

Under **Collection run** the administrator collects from several customers at once: tick customers (with the default amount of their plan prefilled), check the amount per customer, choose one description for the bank statement and one date, and confirm everything in one go. Each customer gets their own pre-notification and their own order; an amount above the maximum is refused and reported per customer. Submitting the same form twice does not create a second order.

A WooCommerce product can also be linked to a plan for one-off direct debits: the customer pays €0.01, gives consent and then has a valid mandate. No subscription starts; the administrator collects manually (one-off or with a collection run).

### Importing existing mandates

Under **Customers → Import existing mandates** the administrator transfers SEPA mandates that were already signed with the organization’s own bank to Mollie, so that customers do not have to sign up again. CSV with a header row: name, email, IBAN, date (signature date) and optionally reference (`name,email,IBAN,date`; Dutch headings work too); `;` or `,` and dates such as `2024-01-31` or `31-01-2024` are recognized, with at most 200 rows at a time. For each row the plugin creates a Mollie customer and a directdebit mandate (IBAN, name, signature date, reference), without a verification payment. The IBAN only goes to Mollie; the last four digits are kept locally. Each customer receives a welcome email with an explanation and their status link. Importing the same row again does not create a second mandate; a row refused by Mollie can be imported again after correction. **Ask Mollie beforehand** whether you may transfer existing mandates and whether customers must be told about the new creditor.

### Fixed subscription

Choose a fixed plan with an amount, month (`1 month`), quarter (`3 months`) or year (`12 months`) and optionally 1–10000 payments. This maximum is the plugin’s own v1 input limit; Mollie decides whether the actual request is valid. After the first pre-notification the plugin creates one **Mollie Subscription** with a future start date, mandateId, directdebit, webhook and metadata. Even with an agreed period of zero days, a subscription does not start on the day of verification. Mollie generates the installments; WordPress does not create them itself.

At most one running or prepared fixed subscription is allowed per local customer/plan. This way a new admin action does not cause a second subscription for the same agreement.

New payment IDs are linked via the **known subscriptionId and customerId**, with a check on environment, amount, currency and payment method. A subscription that is not yet stored locally is checked again. Every subscription payment (webhook) has the subscription fetched again right away, so that the next pre-notification is scheduled in time; in addition, every subscription is checked daily via the API. Mollie may retry failed subscription payments itself; the plugin does not make any additional financial retries.

### Stopping and withdrawing

A secured personal link is valid for seven days and only gives access to that customer’s own data. When it is opened, the token is moved to a private, httponly cookie and the visitor is redirected to an address without the token, so that it does not remain in the address bar, history or server logs. The status page shows the date, type, amount, status and refund/chargeback of each payment. Only a SHA-256 hash of the random 256-bit token is stored. An administrator can have a new link emailed. For logged-in customers, ownership is checked.

**GET never changes consent or subscriptions.** The customer confirms on the status page via a checkbox and a secured POST. Stopping ends the chosen subscription at Mollie; withdrawing immediately blocks new local orders, ends the related subscriptions and revokes directdebit mandates. If an API error occurs, the action stays visible as not completed. Another active external agreement on the same mandate prevents that mandate from being revoked. The administrator must first deal with that agreement at Mollie. A late verification webhook after withdrawal does not activate consent and leads to another external check/revocation.

Direct debits that have already been submitted must be handled separately. The plugin does not offer refunds, chargeback disputes, invoicing, proration, variable bulk collection or a pause function. Refund and chargeback amounts are fetched and shown separately: `paid` can have a chargeback at the same time. The net indication is the payment amount minus refunds and chargebacks, excluding Mollie fees; it is not an accounting balance.

## Reliability, webhooks and cron

The regular payment webhook is:

```
https://your-site.com/wp-json/mollie-incasso/v1/payment/test
https://your-site.com/wp-json/mollie-incasso/v1/payment/live
```

POST with payment `id`, without a WordPress login or nonce. The received status is never trusted. A 200 only follows after storage in the InnoDB queue. Storage errors return 503, rate limiting returns 429. The worker fetches the payment from Mollie on the server and checks its local link. Unrelated resources are ignored without returning customer data. An optional HTTPS proxy override must forward `mi_mode=test/live` correctly to the matching route; a proxy of your own is not part of this plugin.

**Rate limits behind a proxy or CDN.** The form, sign-up and webhook are limited per visitor IP. By default that is `REMOTE_ADDR`. If the site is behind Cloudflare, a load balancer or a reverse proxy, set the proxy addresses, so that all visitors do not share one limit:

```php
define('MOLLIE_INCASSO_TRUSTED_PROXIES', '10.0.0.0/8, 2001:db8::/32');
```

Only if the request comes from such a proxy is one header read: by default `X-Forwarded-For` (from right to left, up to the first untrusted address). For Cloudflare, use the Cloudflare IP ranges as trusted proxies and choose their header explicitly:

```php
define('MOLLIE_INCASSO_CLIENT_IP_HEADER', 'CF-Connecting-IP');
```

Other headers are ignored, even if a proxy passes them on unchanged; a visitor therefore cannot choose their own limit. Hosting companies can also use the filter `mollie_incasso_client_ip`.

Exclude form pages, personal `mi_access`/`mi_return`/`mi_customer` URLs, `admin-post.php` and webhook routes from caching and CDN/full-page caching. Let checkout returns, webhooks and Mollie API traffic through the firewall. Personal pages use no-cache, noindex and no-referrer; upstream caches must respect these too.

Business orders have database-unique references and idempotency keys. Transactions protect local changes; database locks rule out simultaneous processing per customer. The exact outgoing request is stored before it is sent. Queue jobs have unique keys, leases and a generation counter; a webhook that arrives during processing remains available for a next check. The worker runs every minute and keeps going per run until the queue is empty, with a time budget of at most 40 seconds (well below `max_execution_time`) and at most 400 tasks. Tasks have a priority: orders, emails, payment webhooks, stopping and withdrawing go before periodic checks. A lease lasts 180 seconds, with at most eight automatic attempts with back-off; failed tasks are visible and recoverable in Diagnostics. Periodic checks do not silently reset a failed task; only a new event (such as a webhook) or recovery by the administrator does that. SDK network retries are turned off, so that the plugin reconciles first itself.

**Mollie keeps idempotency for only one hour, tied to credentials.** After an uncertain submission the plugin first searches on its own metadata. If no resource is found after 55 minutes or after a key change, it blocks a new create. Check such an order and the profile in question by hand; recovering a job does not bypass that block. There is no button that labels an unknown outcome as failed without proof. An administrator can only have the final outcome recorded after investigation, via a controlled data correction by a developer.

The background tasks run on the regular WordPress schedule (WP-Cron), just like WooCommerce: it starts on website visits, and every Mollie webhook also counts as a visit. Mollie carries out subscription installments itself; only pre-notifications, one-off direct debits and status checks wait for the schedule and may go out a few hours later on a quiet site, well within the pre-notification period. A server cron is therefore **not required**. Diagnostics warns if the tasks have not run for more than three hours. If you want it tighter, have the hosting call `wp-cron.php` every 5 minutes or use WP-CLI:

```cron
*/5 * * * * cd /path/to/wordpress && wp cron event run --due-now --quiet
```

The hourly maintenance is a safety net alongside the webhooks and spreads the work over the day: active customers get one mandate check per day (at a fixed hour per customer), customers waiting for a valid mandate every hour. Abandoned or failed sign-ups (no paid verification) are no longer polled for mandates; their open verification payment is checked until it expires. Payments are checked daily until they are 70 days old and then weekly up to 13 months (chargebacks). Finished tasks older than 30 days are cleaned up. `wp mollie-incasso queue` processes the limited queue directly. Keep an eye on Diagnostics: failed tasks, uncertain orders, sending errors and the last run. A mode switch blocks local processing of the other mode; **external Mollie subscriptions continue to exist**.

## Email and pre-notification

Plugin emails use the organization name as the sender name. Dates follow the language of the plugin texts: Dutch as long as no translation is loaded. **Delivery is the responsibility of the website owner**, just like with WooCommerce emails. Diagnostics gives advice, with links to [WP Mail SMTP](https://wordpress.org/plugins/wp-mail-smtp/) and [FluentSMTP](https://wordpress.org/plugins/fluent-smtp/), recognizes an active SMTP connection and has a **Send test email to myself** button. Without authenticated sending (SPF/DKIM), confirmations can end up in spam, as happened in the online test of October 14, 2026.

Consent, subscription, termination and pre-notifications use a durable outbox with unique event keys. Payment status emails are optional. Default period: **14 calendar days**; a different period requires explicit confirmation in the plan of a deviating agreement with the customer. Review the texts, period, SEPA obligations and consumer rights before going live. The example text is not a statement of legal suitability.

The first pre-notification must have been accepted by `wp_mail` before a financial order is sent. Follow-up pre-notifications follow Mollie’s `nextPaymentDate`, minus the plan’s period. Late cron runs and unusual external changes require operational follow-up: the plugin cannot use a delayed email to automatically hold back installments already running at Mollie. Use reliable SMTP, monitoring and timely profile settings.

Emails show dates in a readable form (for example “October 28, 2026”) and get a Reply-To with the email address in the contact details. For a failed direct debit or chargeback, the WordPress admin email address (filter `mollie_incasso_admin_alert_email`) receives one alert per event, without a personal customer link.

The pre-notification period is at most 21 days for monthly subscriptions, so that the next pre-notification fits within one period; for quarterly and yearly subscriptions it is at most 60 days.

`wp_mail=true` means accepted by the mail server, **not guaranteed delivery**. False is recorded with recoverable errors. If a process crashes while sending, the outcome becomes unknown and the email is not blindly sent again. Diagnostics shows this at the top, with **Resend** or, after checking the mail server log, **Mark as sent**. A waiting direct debit only goes ahead once the pre-notification counts as sent. Personal link tokens are only put together in memory for the email in question; full email texts/tokens are not in the local queue or logs.

## Test/live, staging and copies

**Live is the default** for new installations. The test phase (test mode, test key and deleting test data) is a choice under **Settings → Advanced**, off by default; installations that were in test mode before 0.4 keep the test phase on. Records, tokens, keys and jobs are separated per mode.

In the test phase Mollie never completes a direct debit by itself; it stays pending. Under **Direct debits**, use **Choose test outcome** to decide whether the direct debit is paid or fails; for a paid direct debit you can also simulate a chargeback this way. Dates follow the language of the plugin. Mollie then sends the webhook just as with a real direct debit.

**Languages:** the plugin is written in Dutch and has an English translation (`en_US`, `en_GB`) in `languages/`. Under **Settings → Advanced → Plugin language** you choose Automatic (follows WordPress; any English language gives English), Nederlands or English. Create new translations from `languages/mollie-incasso.pot`.

**Activate live** (Settings or Setup wizard, from 0.5): enter the live key, tick that real money will be collected from now on and click **Activate live**. The plugin uses the live key to check whether Mollie offers iDEAL and SEPA direct debit live; if that fails, nothing changes. The activation is recorded with user and time and only applies to this website at this address and server path. **Disable live and return to the test phase** puts the site back in the test phase; running Mollie subscriptions continue to exist. No server work is needed. Live is never possible on a site with `WP_ENVIRONMENT_TYPE` staging/development/local or on a copied site. Optional for administrators:

```php
define('MOLLIE_INCASSO_ALLOW_LIVE', false); // emergency brake: live always blocked
define('MOLLIE_INCASSO_ALLOW_LIVE', true);  // allow live without activation in the plugin
define('MOLLIE_INCASSO_LIVE_SITE', 'https://your-production-site.com'); // live only at this address
define('MOLLIE_INCASSO_LIVE_KEY', getenv('MOLLIE_INCASSO_LIVE_KEY')); // key outside the database
```

HTTPS is required for live POSTs and for all webhook addresses. A site binding on home URL and server path blocks tasks on a copy; on (re)activation or rebinding, a copy goes to test mode, with the test phase visible. The first activation on a new site keeps the live default. Staging must explicitly use `WP_ENVIRONMENT_TYPE=staging`, without a live key or live flag. Set `MOLLIE_INCASSO_DISABLED=true` where needed during migrations/backups. A byte-identical database/config copy under exactly the same URL and the same path cannot technically be told apart: always set a staging environment and safe secrets on the copy. A mode switch or deactivation never stops external subscriptions.

## Privacy and cleanup

Under **Customers**, a customer whose consent has been withdrawn can be **deleted**, along with all their data in the plugin. This is not possible while there is an open or uncertain payment or while a mandate or subscription is still running at Mollie, and a customer with paid direct debits is kept until the retention period (Settings) after the last payment has passed.

WordPress **Tools → Export/Erase Personal Data** is supported. The export contains the customer, consent and related payment, subscription and masked mandate data. The retention period is configurable, 2555 days by default. The period conservatively starts after the most recent customer change or payment. There is no automatic bulk deletion: deletion follows an explicit WordPress privacy request. Assess the retention obligation, legal basis and policy for your organization.

An erasure request keeps data in the case of active/uncertain agreements, unknown payment outcomes, a running retention period or external verification that cannot be reached. End the agreement externally first; only after the period and a current API check are the customer and related data actually deleted. Payments at Mollie remain subject to Mollie’s own retention policy. An empty local status does not stop an external subscription.

**Delete test data** (Diagnostics, only in test mode and for administrators, after typing `DELETE`; `WISSEN` in the Dutch interface) deletes all test customers, plans, orders, payments, subscriptions, tasks and messages of this website. Live data is never touched; settings and API keys stay in place; Mollie test data and WooCommerce orders/products do not change.

Deactivation keeps data **and external subscriptions**. Uninstall does not clean up anything by default. The Action Scheduler warning of other plugins is only hidden on the plugin’s own direct debit screens; the external tasks and messages on other screens are kept.

Only with the cleanup option explicitly ticked, retention periods passed and a current check of all customer agreements can the plugin delete tables/secrets. If another mode cannot be checked, data is kept. Make a secured backup first; deletion cannot be undone. Log files only contain limited error codes, no API keys or full API payloads. The CSV is limited to 500 customers and neutralizes spreadsheet formulas.

## Source code and reproducible build

The source is in the root of its own GitHub repository (in the theme project under `mollie-incasso/`); the plugin’s own records/statuses are in twelve `wp_mi_*` tables. Schema version 1 creates the tables idempotently with `dbDelta`; migration 2 makes Mollie IDs explicitly case-sensitive. Migration 3 adds the durable WooCommerce checkout link. Migration 4 adds a priority to queue tasks; the collation migration now only runs on installations with schema 1. New schema changes get a higher migration version. The official SDK is pinned in `composer.lock` (**v3.15.0**), PHP-Scoper in `tools/composer.lock` (**v0.18.20**). The ZIP contains all production dependencies under `Lukraak\MollieIncasso\Vendor`, with its own autoloader without global aliases/Composer registration. An existing Mollie/WooCommerce SDK can therefore load next to this version.

Development machine: PHP 8.2+, curl/openssl/zip, Composer. The hosting needs **no Composer**.

```sh
cd mollie-incasso
php tools/build.php /absolute/path/composer.phar ../artifacts/mollie-incasso-1.0.3.zip
```

With Composer on PATH: `php tools/build.php composer` (default output: `dist/mollie-incasso-1.0.3.zip`). The build only uses locks (`install`, not `update`), scopes all production code, checks the SDK/CA bundle and PHP syntax, and creates a ZIP with sorted files and fixed timestamps/permissions. The ZIP contains no dev tools, test fixtures of its own, secrets or unscoped autoloaders. The same source, locks and tool environment produce the same ZIP. Dependencies and `.build/` are generated and are not in Git.

In this repository the build has been tested in the existing PHP 8.2.29 Docker environment. Copy the plugin source to a temporary folder under the locally mounted `plugins/`, run the PHP build command above there and copy the ZIP back to `artifacts/`. Composer 2.10.3 was used locally for this. The source folder outside `plugins/` is leading.

## Checks and external acceptance

See [TESTING.en.md](TESTING.en.md) for the actual test report and reproducible test commands. Only use a **disposable/test database**:

```sh
MI_WP_ROOT=/path/to/wordpress/wp-load.php php tests/integration.php
MI_WP_ROOT=/path/to/wordpress/wp-load.php php tests/sdk.php
MI_WP_ROOT=/path/to/wordpress/wp-load.php php tests/secrets.php
MI_WP_ROOT=/path/to/wordpress/wp-load.php php tests/woocommerce.php
MI_WOO_HPOS=1 MI_WP_ROOT=/path/to/wordpress/wp-load.php php tests/woocommerce.php
```

GitHub Actions (`.github/workflows/tests.yml`) checks the PHP syntax on PHP 8.2–8.4 with every push and runs all suites on a fresh WordPress installation: WordPress 6.8.1 + WooCommerce 9.9.5 on MySQL 8.0, and the latest WordPress/WooCommerce on MariaDB 10.6.

The WooCommerce test requires installed WooCommerce files and uses the real CRUD/cart/Store API classes with simulated Mollie responses. It only creates its own fixture products/orders and deletes them again; use a disposable database. The tests use isolated tables and process-local settings, but an interruption can leave test tables behind. An explicitly created test draft page is deleted after the check. They use a fake gateway/SDK HTTP adapter and intercept `wp_mail`; no real direct debits or emails. The SDK test may load an unscoped SDK that is already present, to check for conflicts.

Tested online with a Mollie test key (WooCommerce route): sign-up, iDEAL test checkout paid/failed/expired, mandate, real webhooks, email, automatic subscription and withdrawal. Still to be done: a one-off recurring test direct debit and a generated subscription payment on the submission date, quarter/year and maximum number, possible failure/chargeback, stopping only, authenticated SMTP and a cron run without a site visit. Mollie may cancel Mollie test subscriptions itself after ten payments. Check the current test limitations. Only after these checks, a review of the consent/SEPA agreements and operational monitoring can you consider going live.

## Verified official sources

- [Recurring payments](https://docs.mollie.com/docs/recurring-payments)
- [Create payment](https://docs.mollie.com/reference/create-payment), [create subscription](https://docs.mollie.com/reference/create-subscription), [get mandate](https://docs.mollie.com/reference/get-mandate)
- [Payment webhooks](https://docs.mollie.com/reference/webhooks), [idempotency](https://docs.mollie.com/reference/api-idempotency), [methods](https://docs.mollie.com/reference/list-methods)
- [Cancel subscription](https://docs.mollie.com/reference/cancel-subscription), [revoke mandate](https://docs.mollie.com/reference/revoke-mandate)
- [Official Mollie PHP SDK](https://github.com/mollie/mollie-api-php), [PHP-Scoper](https://github.com/humbug/php-scoper)
- [EPC 2025 SEPA Direct Debit Core Rulebook](https://www.europeanpaymentscouncil.eu/document-library/rulebooks/2025-sepa-direct-debit-core-rulebook-version-10)

Fields/signatures and the behavior of the pinned SDK were checked during implementation. Mollie and scheme rules can change; maintenance and renewed checks remain necessary.

## Existing WooCommerce subscriptions

**Research from October 14, 2026; no import function has been implemented yet.** The exact payment/subscription plugin and version of the source site are still unknown. The route below was researched for WooCommerce Subscriptions with the official Mollie Payments for WooCommerce plugin. Other subscription plugins need their own adapter.

### Possible routes

| Route | Use | Assessment |
| --- | --- | --- |
| Read directly on the same WordPress site | WooCommerce and Subscriptions are temporarily still installed | Preferred: use WooCommerce objects, keep source IDs and metadata; no paid export plugin needed for an adapter of your own. |
| Take over a CSV from another site | The new plugin runs elsewhere | Possible with an agreed export format including Mollie references, payment data and origin. A regular customer/product export is not enough. |
| Have customers sign up again | Mandate, link or proof is missing; the plan changes substantially | Take over existing data at most as preparation; the customer goes through the normal consent and first payment themselves. |

### Source links that are demonstrably present

The official Mollie WooCommerce source (examined on `dev/develop`, commit `b2a4fcf06f6c006a48b804d64dedecb2c6a23bb5`) contains `_mollie_customer_id`, `_mollie_mandate_id`, `_mollie_payment_id` and `_mollie_payment_mode`. Links can be on the subscription or the original order; the handler has explicit fallbacks to that order. Old versions may differ. The renewal handler receives a WooCommerce payment order and creates a Mollie recurring Payment; a WooCommerce subscription number is therefore not a Mollie subscriptionId.

In an adapter, use the WooCommerce/Subscriptions objects and `get_meta()`, not only SQL on `wp_postmeta`: HPOS can store subscriptions/orders in its own tables. Read the customer, payment gateway, subscription ID, total amount including any fees/tax, currency, interval, next payment in UTC plus site time zone, end/trial dates and open renewal orders. Email alone does not prove ownership of a Mollie customer. API keys do not belong in an export.

### Recommended future import flow

1. **Analyze only.** Detect exact plugin versions and storage type; read page by page via supported source APIs. Show an overview of suitable, needs checking and not supported. This step does not create any payments, customers or subscriptions and changes nothing in WooCommerce.
2. **Validate.** Check the customer, payment and mandate link with the same Mollie organization and the right test/live environment. Only a current valid directdebit mandate fits this version. Keep proof of existing consent and the plan as import origin; do not fill in missing proof with an invented acceptance or verification payment.
3. **Prepare the import.** Choose a suitable plan, store the source site/subscription ID and an immutable snapshot. Unique import references must prevent double imports. Imported records stay blocked for direct debit until the migration is completed.
4. **Switch over in a controlled way.** Take a final snapshot. Deal with existing open payments/retries and block only the relevant old renewals via the supported source plugin flow. Check that no worker can still run them. Do not change or revoke the mandate if the new subscription has to keep using it. Shared use by other subscriptions must be visible. No generic SQL delete of Action Scheduler tasks.
5. **Create the new schedule.** Only after the source direct debit has been blocked and checked, and the administrator has confirmed, create a Mollie Subscription with the right future start date. Respect the existing agreements and pre-notification period; dates that are too close require explicit handling, not silent shifting or double collection. On timeouts, first reconcile on the stored import reference. Only report the new schedule as active after confirmation at Mollie; a failure stays visible as an incomplete migration.

An old valid mandate can technically be reusable if the same organization and agreements continue to apply; this must be checked for each source record. The current normal sign-up flow requires its own verified first payment and local consent. An importer must therefore add a **separate, tested adoption flow**; merely marking records as active bypasses existing security. The existing limit of one active subscription per local customer/plan also requires explicit mapping when there are several source contracts.

Fixed EUR amounts per month, quarter or year are the best fit. Credit cards, weekly/daily intervals, variable amounts, discounts that expire later, trial periods, deviating tax/shipping logic, paused contracts, end dates and open direct debits must be assessed separately. Historical WooCommerce orders are kept as records; an import does not turn them into new direct debits or invoices.

The inventory is based on documentation and official source code. No copy/export of the actual source subscriptions has been examined and no external agreements have been changed. First check the exact source plugin/version or a secured representative export; after that the analyzer and matching adapter can be built and tested with fixtures.

Sources:

- [Mollie WooCommerce subscription handler, examined commit](https://github.com/mollie/WooCommerce/blob/b2a4fcf06f6c006a48b804d64dedecb2c6a23bb5/src/Subscription/MollieSubscriptionGatewayHandler.php)
- [Mollie WooCommerce renewal payload](https://github.com/mollie/WooCommerce/blob/b2a4fcf06f6c006a48b804d64dedecb2c6a23bb5/src/Payment/MollieSubscription.php)
- [Mollie: WooCommerce subscriptions](https://docs.mollie.com/docs/woo-set-up-subscriptions), [mandates](https://docs.mollie.com/reference/mandates-api)
- [WooCommerce: HPOS and CRUD](https://developer.woocommerce.com/docs/features/orders/high-performance-order-storage/recipe-book/)
- [WooCommerce: renewals](https://woocommerce.com/document/subscriptions/renewal-process/), [scheduled events](https://woocommerce.com/document/subscriptions/develop/complete-guide-to-scheduled-events-with-subscriptions/)
- [WooCommerce: migration considerations](https://woocommerce.com/document/subscriptions/migrating-subscribers-woocommerce-subscriptions/)
