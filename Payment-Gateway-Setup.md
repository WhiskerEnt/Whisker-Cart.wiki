# Payment Gateway Setup

Go to **Admin → Payment Gateways** to configure payments.

Whisker supports 4 payment gateways out of the box. Each gateway has test mode — always test with test credentials before going live.

## Razorpay

Best for Indian businesses. Supports UPI, credit/debit cards, netbanking, and wallets.

### Setup

1. Create account at [razorpay.com](https://razorpay.com)
2. Go to **Settings → API Keys** in Razorpay Dashboard
3. Generate a key pair (Key ID + Key Secret)
4. In Whisker admin, go to **Payment Gateways → Razorpay**
5. Enter your Key ID and Key Secret
6. Enable **Test Mode** and use test credentials first

### Test Credentials

Razorpay provides test keys automatically. Use the test key pair from your dashboard. Test card: `4111 1111 1111 1111`, any future expiry, any CVV.

### Webhook (Optional)

For payment verification via webhooks:
1. In Razorpay Dashboard → **Settings → Webhooks**
2. Add webhook URL: `https://yourdomain.com/payment/razorpay/webhook`
3. Select events: `payment.captured`, `payment.failed`
4. Copy the webhook secret into Whisker settings

## Stripe

Best for international stores. Supports 150+ countries, cards, Apple Pay, Google Pay.

### Setup

1. Create account at [stripe.com](https://stripe.com)
2. Go to **Developers → API Keys**
3. Copy Publishable Key and Secret Key
4. In Whisker admin, enter both keys
5. Enable test mode and use test keys first

### Test Credentials

Use Stripe's test keys (start with `pk_test_` and `sk_test_`). Test card: `4242 4242 4242 4242`, any future expiry, any CVC, any ZIP.

### Webhook (Recommended)

1. In Stripe Dashboard → **Developers → Webhooks**
2. Add endpoint: `https://yourdomain.com/payment/stripe/webhook`
3. Select events: `checkout.session.completed`, `payment_intent.succeeded`
4. Copy the webhook signing secret into Whisker settings

## CCAvenue

Popular Indian gateway. Supports cards, netbanking, UPI, wallets, EMI.

### Setup

1. Apply for a merchant account at [ccavenue.com](https://www.ccavenue.com)
2. After approval, log into CCAvenue Merchant Panel
3. Get your **Merchant ID**, **Access Code**, and **Working Key** from Settings
4. Enter all three in Whisker admin
5. CCAvenue provides separate test credentials for sandbox testing

### Important Notes

- CCAvenue requires business verification — approval takes 2-5 business days
- Redirect-based flow (customer goes to CCAvenue page and returns)
- Set your **Redirect URL** in CCAvenue panel to: `https://yourdomain.com/payment/ccavenue/callback`

## NOWPayments (Cryptocurrency)

Accept Bitcoin, Ethereum, USDT, and 300+ cryptocurrencies.

### Setup

1. Create account at [nowpayments.io](https://nowpayments.io)
2. Go to **Store Settings** → generate an API Key
3. Set up **IPN (Instant Payment Notification):**
   - IPN Callback URL: `https://yourdomain.com/payment/nowpayments/ipn`
   - Copy your IPN Secret into Whisker settings
4. Enter your API Key in Whisker admin

### How It Works

1. Customer selects NOWPayments at checkout
2. A crypto invoice is generated with the order amount
3. Customer sends crypto to the provided wallet address
4. NOWPayments confirms payment and notifies Whisker via IPN
5. Order status updates automatically

## General Gateway Settings

### Test Mode vs Live Mode

Every gateway has a **Test Mode** toggle. When enabled:
- Uses test/sandbox API credentials
- No real money is charged
- Useful for verifying checkout flow works

**Always test before going live.** Disable test mode and enter live credentials when you're ready to accept real payments.

### Gateway Priority

Gateways are displayed to customers in the order set by **Sort Order** (lower number = shown first). Only gateways marked as **Active** appear at checkout.

### Multiple Gateways

You can enable multiple gateways simultaneously. Customers choose their preferred payment method at checkout.

---

📧 Need a custom payment gateway integration? **mail@lohit.me**