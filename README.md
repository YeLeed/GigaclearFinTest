# Gigaclear · Fin AI Agent demo site

A demo "My Gigaclear" page for testing two things: the Fin loyalty renewal skill, and Fin recommending a full
fibre package with product cards. Sign in as one of three made-up customers, see their package, what they pay
today and when their contract ends, and chat to Fin from the same page. A demo guide on the left has ready-made
lines for each customer and for the package recommendation. Static files only: nothing to build or install.
Gigaclear hosts this folder on its own infrastructure; Intercom does not host it.

## Password

Both pages open with a login form. Your Intercom team sends the password separately; it is not in these files.
The pages are stored encrypted with that password, so without it a visitor sees only the form: no account page,
no Messenger and no test data. The browser keeps you logged in for the tab, or on the device if you tick
"Remember on this device". To change the password, ask Intercom for a new copy of the files.

## Hosting

Put `index.html`, `account.html` and `.nojekyll` on any static web host you already use: an internal web server,
a static site in your own cloud storage, or GitHub Pages in your own GitHub organisation. All paths are relative,
so the site runs at a domain root or under a sub-path. The login needs `https`; over plain `http` a browser will
not decrypt the pages, except on `localhost`.

GitHub Pages, if that is what you use:

1. Create a new repository in your GitHub organisation. Pages works from a private repository on the GitHub Team
   and Enterprise plans; on the Free plan the repository has to be public.
2. Copy `index.html`, `account.html` and `.nojekyll` to the repository root and commit to `main`. `.nojekyll` is
   an empty hidden file that tells GitHub to publish the files as they are. If your upload skips hidden files,
   add it in the repository with Add file, Create new file.
3. In the repository: Settings, Pages, Build and deployment, Source: **Deploy from a branch**, Branch: `main`,
   folder `/ (root)`, Save.
4. After one to two minutes the site is at `https://<org>.github.io/<repo>/`.

To try it on one laptop without hosting it: run `python3 -m http.server 8787` in this folder and open
`http://localhost:8787/`.

## Using it

1. Enter the password, then choose a customer to sign in as: Martin Ashby, Sarah Linton or Daniel Costa.
2. The account page shows that customer's package, today's price with the discount, the contract end date, the
   price from that date without a new contract, the renewal offer already emailed, and the details the loyalty
   team asks for at security.
3. Open the chat from the round button at the bottom right, or use the demo guide on the left: each customer has
   two conversations with numbered lines. Click a line to put it in the chat box, then press Enter to send it.
   Line 1 starts a new conversation. Each row says what Fin should do, with the prices to expect. Wait for
   Fin's reply before sending the next line. If Fin asks you to repeat your question, click the same line again
   and send it.
4. The Guardrails tab has two checks of things Fin must never do.
5. The "Product recommendation (with product images)" tab shows Fin as a sales adviser for someone joining
   Gigaclear: it shows the three full fibre packages as product cards, asks about the home and recommends one.
   These lines work whoever is signed in. The cards show best with the chat window at its wider size.
6. "Start a fresh chat" clears the chat and starts again as a new visitor. Signing in as another customer does
   the same.

Your own wording works too: the guide lines are a starting point, not a script Fin depends on.

## Good to know

- The chat does not know who is signed in on the page. Fin runs the same security check a loyalty adviser runs,
  and the answers are on the account page under "Your details".
- The three customers, their addresses, emails, phone numbers and prices are made up. The postcodes cannot exist.
- Prices follow Price Matrix 4. Which price Fin opens at and how far it can come down are working assumptions
  for this demo, to be agreed with Gigaclear.
- The package recommendation uses the three packages and the new-customer prices shown on gigaclear.com on
  17 December 2026, with card pictures made from the artwork on that page. Which package Fin recommends for a
  home, and which Smart WiFi option, are working assumptions for this demo and not the rule in Gigaclear's own
  package finder, so the two can differ; to be agreed with Gigaclear. Smart WiFi prices are not on the public
  site, so Fin says they show at checkout.
- Product cards appear on package questions. The renewal conversation itself is text only.
- The account lookup, the pre-contract documents, the completed renewal and the adviser callback are stand-ins
  inside the Fin workspace. No email is sent, no order is placed and no callback is booked.
- Contract end dates are counted from today, so they never go out of date, and the page and Fin always agree.
- A renewal completed in chat does not change the account page: the page always shows the starting position, so
  every test starts from the same place.
- The page adds `intercomTest=true` to its own address. That is how the Messenger shows before the workspace is
  set live, and it is harmless.
- Everything Fin knows and does lives in the Fin workspace, not in these files. If the Messenger does not appear
  or Fin stops answering, contact your Intercom team.

## Visibility

The password keeps out anyone who comes across the address. It is one shared password, so treat it as a lock on
the door and not as access control: whoever has it can pass it on. If your host has its own access control, use
that too. Both pages carry a `noindex` tag, which asks search engines not to list them, and a badge and footer
that mark them as a demo. Anyone who opens the site with the password can chat with the Fin agent of the
evaluation workspace. The files contain no API secrets. Take the site down when the evaluation ends.

## What the page loads

- The Intercom Messenger from `https://widget.intercom.io/widget/ob0sg8vy` and the EU Messenger API at
  `https://api-iam.eu.intercom.io` (workspace `ob0sg8vy`, hosted in the EU), plus the Messenger's own scripts and
  images from Intercom's content delivery network.
- The Outfit typeface from Google Fonts.

Nothing else, and none of it before the password is entered.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The sign-in page, encrypted, behind the login. |
| `account.html` | The account page, encrypted, behind the same login. |
| `.nojekyll` | Empty file for GitHub Pages. Harmless on any other host. |
| `README.md` | This file. It does not need to be uploaded. |
