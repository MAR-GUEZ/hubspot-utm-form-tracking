# HubSpot UTM Tracking & Contact Form Loader

This repo contains scripts to reliably capture UTM parameters (including `gclid`) across a site, carry them forward, and inject them into HubSpot forms.

## Features
- Captures first-touch UTM parameters and `gclid`, stores them in `localStorage` and cookies for 90 days.
- Appends UTM parameters to internal links for carry-forward.
- Automatically injects UTM/gclid values into hidden HubSpot form fields at submit time.
- Hardened HubSpot loader that:
  - Ensures the form always renders inside a target container.
  - Removes stray embeds from the footer.
  - Works with consent managers and JS optimizers.

## Setup

### 1. Add hidden fields in HubSpot
In your HubSpot form, add hidden fields with these internal names:
- `utm_source`
- `utm_medium`
- `utm_campaign`
- `utm_term`
- `utm_content`
- `gclid`

### 2. Add the attribution script site-wide
Include `attribution.js` before the closing `</body>` tag on all pages. Remember to update the contact page URL in `attribution.js` if it's not `/contact`
You can simply copy/paste the contents of `attribution.js` to your footer or upload the file and reference it with:
```html
<script src="/path/to/attribution.js"></script>
```

### 3. Embed the Contact form loader

On your Contact page, add the contents of hubspot-form.html to embed the form. Remember to replace `REPLACE_WITH_PORTAL_ID` and `REPLACE_WITH_FORM_ID` with your actual HubSpot portal and form IDs.

### 4. Test with a dummy URL
Use a URL like:

```
https://YOUR-WEBSITE.com/?utm_source=linkedin&utm_medium=cpc&utm_campaign=test_campaign&utm_term=dummy_keyword&utm_content=sample_ad&gclid=12345-test-clickid
```

Submit the Contact form and verify the hidden fields populate in HubSpot.


⸻

Notes
	•	Ensure https://js.hsforms.net/forms/v2.js and https://www.google.com/recaptcha/ are not blocked or deferred by performance plugins or CMPs.
	•	If you need to exclude certain internal links from UTM carry-forward, add data-no-utm="true" to those <a> tags.
	•	Remember to update the contact page URL in `attribution.js` if it's not `/contact`.