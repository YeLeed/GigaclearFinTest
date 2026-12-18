# Gigaclear · Fin AI Agent demo site

A demo "My Gigaclear" page for testing the Fin loyalty renewal skill and two ways Fin recommends a full fibre
package: a conversation with product cards, and a package finder that asks its questions on a form and takes the
order in the chat. Sign in as
one of three made-up customers, see their package, what they pay today and when their contract ends, and chat to
Fin from the same page. A demo guide on the left holds 16 numbered use cases with ready-made lines, in three
groups: contract renewal, then the two package recommendations. Static files only: nothing to build or install.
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
3. Open the chat from the round button at the bottom right, or use the demo guide on the left. It has three
   groups holding 16 numbered use cases, and each use case is its own conversation. Click a group to open it,
   click a use case, then click its lines in order: each line goes into the chat box, and Enter sends it. Line 1 starts
   a new conversation. Each use case says what Fin should do, with the prices to expect. Wait for Fin's reply
   before sending the next line. If Fin asks you to repeat your question, click the same line again and send it.
   A renewal use case names its customer and has a "Sign in as" button that shows that account on the page;
   it is optional, because Fin runs its own security check in the chat.
4. An orange tile marked "Click to fill in the form" or "Click to pick on the card" acts on the form or card
   Fin has just sent. One click fills in the form; you then press the button on the form yourself, which the
   guide outlines in orange. On a card, one click picks the option. If Fin has not sent a form or card, the same
   click puts a typed answer in the chat box instead. You can also fill in the form or click the card by hand.
5. Use cases 1 to 8, "Contract renewal", are the renewal conversations: two each for Martin, Sarah and Daniel,
   then two guardrail checks of things Fin must never do.
6. Use cases 9 to 12, "Product recommendation (with product images)", show Fin as a sales adviser for someone
   joining Gigaclear: it shows the three full fibre packages as product cards, asks about the home and recommends
   one. These lines work whoever is signed in. The cards show best with the chat window at its wider size.
7. Use cases 13 to 16, "Product recommendation (interactive form + product images)", are the second way to do the
   same job, taken through to
   an order. Fin shows the packages and offers a few quick questions; say yes and it sends one form about the
   home. It confirms full fibre is available at the postcode, recommends a package with its picture and offers
   the choice on a card. It then takes the order on a second form, shows the order and the key terms, and places
   the order when you confirm on the card. Change an answer along the way in your own words and Fin works it out
   again. A postcode starting ZZ shows what Fin says where the network has not arrived.
8. "Start a fresh chat" clears the chat and starts again as a new visitor. Signing in as another customer does
   the same.

Your own wording works too: the guide lines are a starting point, not a script Fin depends on.

## Good to know

- The chat does not know who is signed in on the page. Fin runs a short security check before it discusses the
  account: customer number or postcode, full name and the first line of the address, with the account holder
  confirmation as one sentence. The answers are on the account page under "Your details". The registered email
  address and telephone number in the recontracting SOP are left out to keep the check short, and can be added
  back as fields.
- The three customers, their addresses, emails, phone numbers and prices are made up. The postcodes cannot exist.
- Prices follow Price Matrix 4. Which price Fin opens at and how far it can come down are working assumptions
  for this demo, to be agreed with Gigaclear.
- The package recommendation uses the three packages and the new-customer prices shown on gigaclear.com on
  17 December 2026, with card pictures made from the artwork on that page. Which package Fin recommends for a
  home, and which Smart WiFi option, are working assumptions for this demo and not the rule in Gigaclear's own
  package finder, so the two can differ; to be agreed with Gigaclear. Smart WiFi prices are not on the public
  site, so Fin never quotes one and leaves Smart WiFi out of the order.
- The package finder in use cases 13 to 16 works its recommendation out from one fixed rule, so the same
  answers always give the same package. That rule is the same working assumption, written down once, and can be
  replaced with Gigaclear's own.
- Product cards with pictures appear on package questions outside the package finder. Inside the package
  finder the recommended package shows as a picture in Fin's message. In the renewal and in the package finder
  Fin sends forms and choice cards: the security check, the choice of renewal, the Contract Summary
  confirmation, the questions about the home, the order details and the order confirmation. A typed answer
  always works in place of a form or a card. A form or card that is left unanswered closes after a few minutes;
  ask again and Fin sends a new one.
- The order in the package finder is a stand-in inside the Fin workspace. The postcode check counts every
  well-formed UK postcode as covered except ones starting ZZ. No order is placed, no Contract Summary is
  emailed and no installation is booked. The home phone prices, the key terms Fin reads out and the 14-day
  cancellation wording are working assumptions, to be replaced with Gigaclear's own sales wording. Fin never
  asks for bank or card details: it says the Direct Debit is set up through a secure link.
- Forms and choice cards are an early-access Fin feature, switched on for this evaluation workspace. Your
  Intercom team can say when it becomes generally available.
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
