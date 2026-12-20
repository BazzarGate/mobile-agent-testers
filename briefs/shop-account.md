# Brief: a shopping app, with a test account

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
The goal changes: another run covers the guest screens, this one covers the account.

The test account is in `briefs/test-account.private.txt`: the phone number, a space, then the
fixed verification code (OTP) of this test account. Read it once. No SMS has to be read.
Never write the phone number or the code in the report, the findings or a file: say
"the test phone" and "the test code". If the file is missing or has only one value, or the
login is refused twice with the right details, stop and report a setup problem.
Never enter another phone number. If the country code is already on the screen, type the
number without it.

## Never do this
- Never place an order, book or pay: stop before the button that confirms it. Never type
  a card number, even a made-up one.
- Never register, or reset or change the password, the phone number or the e-mail.
- Ask for a code only to log in with the test phone, and never tap "resend".
- Never delete the account. Never post a review, send a form, call, or message anyone.
- Change only what you can put back, and put it back.

## Your goal, as your persona
Use about 60 actions instead of 30, then write the report.
1. Reach the login by going through the onboarding with Next, not Skip: Skip can open an
   empty login page, a known problem. If the login page is empty, wait 10 s, then close and
   open the app once; if it is still empty, report it and stop. Try the login empty, then with the test phone. On the
   code screen, enter one wrong code and read the message. Only once: more could lock
   the account.
2. Enter the test code to log in. Check what changes on the main screen and the account.
3. Open every account screen: profile, orders, addresses, favourites, notifications,
   wallet or points, settings, language. Open one past order if there is one.
4. Start adding an address named "TEST", save it empty first to read the errors, then
   fill it, save it, edit it and delete it.
5. Add a product to the cart and to the favourites. Close the app, open it again: is the
   login kept, and the cart? Do not clear the app's data.
6. Go through the checkout up to its last screen: address, delivery, payment choices,
   totals, a wrong promo code. Stop before the button that confirms the order.
7. Empty the cart and the favourites you added, then log out. Check that the account
   screens no longer show anything of the account, also after Back.

Skip a step the app has no screen for, and say so in one line.

## Check most carefully
- Totals: products, delivery, discount and sum add up, and match the cart.
- Arabic, if it is your persona's language: mirrored layout, no text left in English.
- Error messages: they say what to fix, and keep what was typed.
- Personal data still visible after the logout: blocker.
- Text left from development: placeholder words, raw keys, technical errors.

In the report, add a table of the 7 steps with: passed, failed, or not reached and why.
