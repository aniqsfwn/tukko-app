# Tukko

Tukko is a home repair marketplace for Malaysia that matches customers with verified tukang (tradespeople) and holds the payment until the job is done.

A customer describes the problem in their own words, in English, Malay or a mix. An assistant turns it into a job ticket, Tukko lists the tukang who can legally and practically take it, and the customer books one and pays the full price, which Tukko holds. The tukang is paid when the customer confirms the work, or when the confirmation window passes. Every tukang's identity and licences are checked before they get any job, and customers' phone numbers and email addresses are never shown to them.

This repository holds Tukko's release: ready-to-run images and the files that start them. The source code is kept private.

## What it does

- **For customers:** job intake through a chat with an AI model (or a short form), safety advice for dangerous problems, a ranked list of matching tukang with their ratings, prices and free windows, payment held by Tukko, chat inside the app, extra-work quotes to accept or counter, confirmation or a dispute, reviews, favourites and one-step rebooking, reports, and notifications in the app and by email.
- **For tukang:** identity verification with the in-app camera (MyKad, a selfie holding a one-time code, face match), certificates or "verified by experience" for each skill, a profile drafted by AI from rough notes, working hours, areas and blocked dates, payouts, and the job flow from request to done with photos.
- **For admins:** review queues for identities, certificates and services with the checks' flags, dispute and flagged-booking decisions, reports, strikes and bans, held chat messages, payment reconciliation and the audit log.
- **Behind the scenes:** a booking state machine with timers that survive restarts, cancellation rules and fees, a chat guard that blocks contact details and payment outside the app, rate limits, encryption of personal data, data retention and nightly reconciliation.

## Screens

| | |
|---|---|
| ![The landing page: the hammer-T logo, the headline and the trade picker beside a pegboard holding photographs of the work](docs/screens/landing.webp) | ![Explore: the catalogue by trade, each with a photograph, its price guides and a way to request it](docs/screens/explore.webp) |
| The landing page | Explore: every service with its price guide |
| ![Choose your tukang: tukang cards with their rating, jobs done, badges, the times they can come and the price for the job](docs/screens/choose-tukang.webp) | ![A booking waiting for the customer's confirmation, on a phone](docs/screens/booking.webp) |
| Choosing a tukang for a job | A booking on a phone, waiting for the customer to confirm the work |
| ![The tukang dashboard: new requests, today's jobs and payouts](docs/screens/tukang-dashboard.webp) | ![An identity check in the admin console: the MyKad and selfie photos, the comparison and the decision](docs/screens/admin-identity.webp) |
| The tukang's dashboard | An identity check in the admin console |

## Run it on your computer

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine with Compose), about 4 GB of free memory and an internet connection.

**1. Get the release.** Clone this repository, then download the two image files from the [latest release](https://github.com/aniqsfwn/tukko-app/releases/latest) into the same folder, either from the release page or with the GitHub CLI:

```
git clone https://github.com/aniqsfwn/tukko-app.git
cd tukko-app
gh release download v1.0.0 --repo aniqsfwn/tukko-app
```

**2. Load the images** into Docker:

```
docker load -i tukko-api-1.0.0.tar.gz
docker load -i tukko-web-1.0.0.tar.gz
```

**3. Start Tukko:**

```
docker compose up -d
```

The first start creates the database and loads the sample data, which takes a minute or two. Then open:

- **http://localhost:8080**: Tukko itself. It works in a desktop browser and on a phone-sized window, and can be installed to the home screen.
- **http://localhost:8025**: the mail inbox. Every email Tukko sends lands here, including sign-up links and phone codes, so you can also create new accounts.

`docker compose down` stops Tukko and keeps its data; `docker compose down -v` removes the data too, and the next start loads fresh sample data. If port 8080 or 8025 is taken, copy `.env.example` to `.env` and change `TUKKO_PORT` or `MAIL_PORT`.

## Verify the download

The release is published with SHA-256 checksums and a GPG signature, so you can confirm you have the genuine, unaltered build before you load it. `gh release download` (step 1) fetches the checksum, signature and key files alongside the images; from the release page, download them too.

Check the checksums:

```
sha256sum -c CHECKSUM.txt
```

Check the signature (optional):

```
gpg --import tukko-release-signing-key.asc
gpg --verify tukko-api-1.0.0.tar.gz.asc tukko-api-1.0.0.tar.gz
gpg --verify tukko-web-1.0.0.tar.gz.asc tukko-web-1.0.0.tar.gz
```

The signing key's fingerprint is `BF43 C25B 7051 DF42 7A56 386D 89CE EA0C 0A7A 5B87`.

Each container also checks its own files when it starts and refuses to run if they have been changed, so a copy that was altered after download stops itself with an "integrity check failed" message instead of running.

## Accounts to try

Every sample account uses the password `Tukko-try-2026!`. Tukang and admins also sign in with a two-step code: add the key `JBSWY3DPEHPK3PXP` to any authenticator app (Google Authenticator, Microsoft Authenticator, 1Password and others), which then shows the current code.

| Role | Email | What to look at |
|---|---|---|
| Customer | `customer1@dev.tukko.example.com` | Describe a problem on the home page, choose a tukang and a time, pay, chat, confirm the work and leave a review. Bookings shows every stage. |
| Tukang | `tukang5@dev.tukko.example.com` | New requests, today's jobs, marking a job done with photos, extra-work quotes, profile, hours and payouts. |
| Admin | `admin1@dev.tukko.example.com` | Identity and certificate reviews, disputes, reports, held messages and payment checks. |

There are thirty customers (`customer1` to `customer30`), forty tukang (`tukang1` to `tukang40`, from live to every stage of verification and a suspended one) and two admins, with bookings in every status. Sign in to two roles at once in two browsers, or one normal window and one private window, to see both sides of a booking.

## Test mode

This copy of Tukko talks to no outside service, so nothing it does costs money or reaches a real person:

- **Payments:** the payment page shows "Pay (test mode)". Holding, releasing, refunding and paying out all work as they would with real money.
- **Email and phone codes:** they go to the mail inbox above.
- **AI:** without an API key, the job intake and the chat guard answer from a fixed script that recognises the common trades. To use the live models, put an Anthropic API key in `.env` as `.env.example` describes and start Tukko again.
- **Bot check:** the sign-up page uses Cloudflare Turnstile's test key, which always passes.

## Licence

Copyright © 2026 Aniq Safwan. All rights reserved. You may run this release to try Tukko; see [LICENSE](LICENSE) for what is and is not allowed. The photographs in the app are credited in [docs/image-credits.md](docs/image-credits.md). The app's own terms for people who use it are its End User Licence Agreement, at `/licence` in the app.
