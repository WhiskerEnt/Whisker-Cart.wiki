# Privacy and Cookie Consent

**Admin → Settings → Privacy**

Off by default. Whether your store needs a cookie banner is your call, and it depends on where your customers are.

---

## Do you need one?

If you sell to the **EU or UK**, yes — asking before setting non-essential cookies is required there, and so is making refusal as easy as acceptance. Several other regions have similar rules and more are adding them.

If you sell only domestically somewhere without such rules, and run no analytics or advertising scripts, you can leave it off.

> Choosing a European timezone during installation switches the banner on for you. You can always change it.

---

## Turning it on

| Setting | What it does |
|---|---|
| **Banner** | On or off |
| **Heading** | The banner title |
| **Message** | A sentence or two on what you use cookies for |
| **Policy Link** | Optional. Adds a "Read our policy" link |
| **Analytics** | Whether to offer the analytics category |
| **Marketing** | Whether to offer the marketing category |
| **Policy Version** | Raise it to ask everyone again |

Only offer a category you actually use. Asking about advertising cookies you do not set adds friction for no reason, and invites the question of what exactly you are doing.

---

## What shoppers see

Three buttons of equal weight: **Reject optional**, **Customise**, **Accept all**.

Equal weight is the point. A banner where "Accept" is a big coloured button and "Reject" is faint grey text is the pattern regulators have been fining people over. Whisker gives them the same size, the same font and the same prominence.

**Customise** opens a switch per category:

| Category | Can it be switched off? |
|---|---|
| **Strictly necessary** | No. The cart, sign-in and checkout need these. |
| **Analytics** | Yes, and it starts off |
| **Marketing** | Yes, and it starts off |

Nothing optional is pre-ticked. A pre-ticked box is not consent.

A **Cookie Settings** link appears in the footer so a shopper can change their mind later.

---

## What gets recorded

The answer is stored in the browser for six months: which categories were granted, when, and against which version of your policy.

Raise **Policy Version** when your cookie policy changes and everyone is asked again — the old answer no longer applies to a policy they never saw.

---

## Gating your own scripts

Analytics and advertising tags must not run until the shopper has agreed. Wrap them:

```html
<script>
  WhiskerConsent.onAllow('analytics', function () {
    // your analytics snippet goes here
  });
</script>
```

The callback runs immediately if consent was already given, and the moment it is given otherwise. Nothing runs if the shopper refuses.

Available to your own code:

| Call | Returns |
|---|---|
| `WhiskerConsent.get()` | The stored record, or `null` if unanswered |
| `WhiskerConsent.allows('analytics')` | `true` or `false` |
| `WhiskerConsent.onAllow(category, fn)` | Runs `fn` now or when granted |
| `WhiskerConsent.reopen()` | Shows the banner again |

Use `onAllow` rather than checking `allows()` once on page load — otherwise a shopper who accepts will not be counted until their next page view.

---

## What Whisker itself sets

Whisker's own cookies are strictly necessary and are not affected by the banner:

| Cookie | Purpose |
|---|---|
| Session cookie | Cart contents, sign-in, checkout, and the CSRF token |
| `wk_cookie_consent` | Remembers this answer |

Whisker ships no analytics or advertising scripts of its own. The optional categories exist for tags **you** add.

---

## See also

- [[Configuration and Settings]] — store details and policy pages
- [[Theming and Customization]] — restyling the banner
