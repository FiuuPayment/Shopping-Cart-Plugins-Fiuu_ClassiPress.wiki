# Installation for ClassiPress Plugins

## Which version to use

| Branch | Plugin folder | Status |
|---|---|---|
| [`classipress1.0_normal`](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_ClassiPress/tree/classipress1.0_normal) | `classipress1.0_normal/` | **Recommended** — actively maintained |
| [`main`](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_ClassiPress) | `classipress_molpay_normal/` | Legacy source copy, kept for reference |

Always install from the branch above, not from a prebuilt zip file found elsewhere. Standalone zips go stale — outdated script, missing security hardening — while the repo branch is the version we actively maintain.

> **Note:** a standalone zip labeled "v1.1" was previously distributed separately from this repo. It contains no code changes beyond a callback URL correction, and is byte-identical to the `main` branch's `classipress_molpay_normal/` folder above — it is not a newer or different version. If you have that zip, `main` already contains everything in it.

## Step 1 — Get the plugin code

**Option A — Download ZIP (no git required)**
1. Go to the [`classipress1.0_normal` branch](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_ClassiPress/tree/classipress1.0_normal).
2. Click **Code → Download ZIP**.
3. Unzip it. Inside, find the `classipress1.0_normal/` folder — this is the plugin. (The download also includes the repo's `README.md`; you don't need that part.)
4. Re-zip just the `classipress1.0_normal/` folder on its own — WordPress expects the plugin folder at the top level of the zip you upload.

**Option B — Git clone (for developers / easier updates later)**
```
git clone --branch classipress1.0_normal https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_ClassiPress.git
```
The `classipress1.0_normal/` folder inside is the plugin.

## Step 2 — Install into ClassiPress

- **Via WP Admin:** Plugins → Add New → Upload Plugin → select the `classipress1.0_normal.zip` you made in Step 1 (Option A) → Install → Activate.
- **Via FTP/file manager:** Copy the `classipress1.0_normal/` folder directly into your ClassiPress site's `wp-content/plugins/` directory, then activate it from the Plugins admin page.

## Step 3 — Configure the plugin

1. In the WordPress admin, open the Fiuu/MOLPay payment settings screen.
2. Enter your **Merchant ID** and **Verify Key**.
3. Save changes.

## Step 4 — Set up your Fiuu Merchant Portal

1. Log into the [Fiuu Merchant Portal](https://portal.fiuu.com).
2. Under Transaction Settings, set the Return URL, Notification URL, and Callback URL to your site's endpoint.
3. Save.

## Support

Submit an issue to [this repository](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_ClassiPress) or email support@fiuu.com.
