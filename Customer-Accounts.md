# Customer Accounts

Customers can create an account to see their orders, reorder, keep addresses
and follow their support tickets. This page covers what the signup form asks
for and how customers sign in. Both are set in **Admin → Signup & Sign-in**.

## The signup form

Email and password are always asked for and always required. An account is
reached by its email address and proved by its password, and order
confirmations and password resets are sent to that address.

Four more fields can each be set to **Not asked**, **Optional** or
**Required**:

| Field | Default | Notes |
|---|---|---|
| First name | Required | |
| Last name | Required | |
| Username | Not asked | See [Signing in with a username](#signing-in-with-a-username) |
| Phone | Optional | Checked for the right number of digits for the country chosen |

A shop upgrading from an earlier version keeps the form it had: names
required, phone optional, no username.

Switching a field off hides it from the signup form and the customer's
profile. Anything customers already gave is kept, not deleted, and appears
again if the field is switched back on.

## Your own fields

**Add a field** at the bottom of the screen asks for anything else a shop
needs: a company name, a VAT number, a trade or retail choice, a date of
birth.

| Type | What the customer sees |
|---|---|
| Short text | A one-line box |
| Long text | A box several lines tall |
| Number | A box that accepts only a number |
| Dropdown | A list of choices, entered one per line. Needs at least two |
| Tick box | A single box to tick, such as agreeing to trade terms |
| Date | A date picker |

Each field can be:

- **Required** or optional
- Asked **on the signup form**, or kept for the **profile only**, where
  customers can fill it in later without it slowing down signup
- Given a **placeholder**, shown faintly in an empty box, and **help text**,
  shown underneath it

Customers can change their answers on their profile at any time. Answers
appear on the customer's page in the admin.

**Editing a field** keeps its answers, including when the label changes.
Setting its status to **Off** hides it everywhere and keeps the answers.
**Deleting** a field deletes every answer given to it; the confirmation says
how many there are.

## Signing in with a username

Set **Customers sign in with** to *Their email address or a username*. The
signup form then asks for a username, and the sign-in screen accepts either.

- A username is 3 to 40 characters: letters, numbers, dots, dashes and
  underscores, starting with a letter or number.
- It cannot contain `@`, so a username is never mistaken for an email
  address.
- Two customers cannot share one, whatever the letter case: `AshaT` and
  `ashat` are the same username.
- Customers can change their username on their profile.

Turning on username sign-in while the username field is set to *Not asked*
switches the field to *Optional*, since nobody could sign in with a username
they were never asked to choose.

Customers who registered before usernames were turned on have none, and sign
in with their email address as before. They can add one on their profile.

## Passwords

A customer who registered through the signup form changes their password on
their profile, entering the current one first.

A customer whose account was created at checkout has no password yet. Their
profile shows a **Set Your Password** box instead, which needs no current
password. Once they set one, it becomes the normal change-password form.

## Mistakes at signup

If something on the form is wrong, the customer is sent back with a message
saying what, and everything they typed is still there apart from the
password.

Each connection may create three accounts an hour. Mistakes do not count
towards that; only accounts actually created do.

## Erasing a customer's data

**Pseudonymize** on a customer's page in the admin replaces their name,
email and phone, clears their username, and deletes their answers to your own
fields, along with their addresses and carts. Their orders are kept, with the
contact details removed, for tax and accounting records.
