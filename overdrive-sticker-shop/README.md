# OVERDRIVE Sticker Shop — Go Live Guide

This turns your site into a real store that takes real payments from
anywhere in the world, using Stripe (payment processor) + Netlify (free hosting).

You don't need to write any code — just follow these steps.

## 1. Create your Stripe account
1. Go to https://dashboard.stripe.com/register and sign up.
2. You can start in **test mode** immediately (no bank details needed yet)
   to try everything out with fake cards.
3. Go to **Developers > API keys** in the Stripe dashboard.
4. Copy the **Secret key** (starts with `sk_test_...` while in test mode).
   Keep this private — never put it in the HTML file or share it publicly.

## 2. Put this project on GitHub
1. Create a free account at https://github.com if you don't have one.
2. Create a new repository (e.g. "overdrive-sticker-shop").
3. Upload all the files in this folder to that repository
   (drag-and-drop works fine on github.com — use "Add file > Upload files").

## 3. Deploy to Netlify (free)
1. Go to https://app.netlify.com and sign up (you can use your GitHub account).
2. Click **Add new site > Import an existing project**.
3. Pick your GitHub repo. Netlify will detect `netlify.toml` automatically —
   leave the build settings as they are and click **Deploy**.
4. Once deployed, go to **Site configuration > Environment variables**.
5. Add a variable:
   - Key: `STRIPE_SECRET_KEY`
   - Value: the secret key you copied in step 1
6. Trigger a redeploy (Deploys tab > Trigger deploy) so the function picks up the key.

## 4. Test it
Your site is now live at a URL like `https://your-site-name.netlify.app` —
that link works for anyone, anywhere, right now.

Add an item to cart, hit checkout, and pay with Stripe's test card:
- Card number: `4242 4242 4242 4242`
- Any future expiry date, any 3-digit CVC, any postal code

You'll land back on your site with an order confirmation.

## 5. Go live with real money
1. Back in Stripe, click **Activate your account** and fill in your
   business/personal details and bank account (this is how you get paid out).
2. Once activated, go to **Developers > API keys** again and copy your
   **live** secret key (starts with `sk_live_...`).
3. In Netlify, update the `STRIPE_SECRET_KEY` environment variable to this
   live key, and redeploy.
4. That's it — real cards will now be charged for real.

## Extras worth knowing
- **Custom domain**: In Netlify, go to Domain settings to connect a domain
  you own (e.g. overdrivestickers.com) instead of the netlify.app address.
- **More payment methods**: In Stripe, go to Settings > Payment methods to
  turn on Apple Pay, Google Pay, and local options for other countries.
- **More countries for shipping**: edit the `allowed_countries` list in
  `netlify/functions/create-checkout.js`.
- **Currency**: Checkout charges in USD by default. Stripe can auto-convert
  and display local currencies at checkout via a dashboard setting called
  Adaptive Pricing, if you want prices shown in the buyer's own currency.
