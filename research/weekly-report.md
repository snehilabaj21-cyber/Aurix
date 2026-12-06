# Aurix Weekly Report: Problems, Fixes and Lessons

**Author:** Aarya Kanitkar
**Project:** Aurix, a browser-based 3D jewelry design tool with a marketplace
**Period:** Oct 18 to Nov 29, 2026

Weeks run Monday to Sunday. Dates come from commits and session records, so some are approximate. "AI" means the AI coding assistant. Lessons are suggested wording.

## Week of Oct 12–18: Setup

**Built:** connected to the shared GitHub repository, wrote design guidelines, and added the jewelry design studio and product requirements.

| Problem | Fix or outcome |
|---|---|
| My local folder wasn't a Git repository | The AI cloned the shared repository into it |
| The repository was empty and the first push went to a `design-guidelines` branch, which GitHub listed as the default | Created `main` from the same commit. The two branches had to be kept in step by later merges |

**Lesson:** decide on the main branch before the first push.

## Week of Oct 19–25: First Supabase and accounts work

**Built:** added the Supabase folder layout for GitHub, and tried account sign-up in a separate test folder.

| Problem | Fix or outcome |
|---|---|
| I had linked GitHub to Supabase, but accounts still didn't work | The code still had placeholder project details, the account code was only on my computer, and the link alone didn't connect the app |
| The AI couldn't see my Supabase project | It listed steps for me to check in the dashboard |
| Email and password boxes showed white | The styling was fixed |

**Lesson:** connecting two services is not the same as configuring the app to use them.

## Week of Oct 26–Nov 1: 3D design, STL export, marketplace and research

**Built:** discovery report figures, new prongs, STL export with a mesh check, pendants and name plates, a marketplace and a new login page. Supabase accounts and saved designs were also added to the shared code.

### 3D design and export

| Problem | Fix or outcome |
|---|---|
| Prongs cut through the stone and their tip balls floated elsewhere | Prongs were rebuilt to follow the outside of the stone, with rounded tips |
| Deeper testing found problems with rotated stones, thick prongs, halos, rails and bezels | Fixed the geometry. The final 1,000-design sweep was clean apart from a 0.05 mm overlap on one heart prong |
| An AI fix produced invalid numbers, and the AI's own overlap check missed them | Added a specific check for invalid numbers and removed the cause |
| Some stone cuts produced broken triangles and open edges in the STL | The new mesh check found them, and the outlines were cleaned |
| Some name plate geometry and letters (`g`, `f`) failed the print check | Fixed, then tested all 66 characters in 3 typefaces |
| Text patterns in the prompt reader lost characters during editing | The affected lines were rewritten |

STL files were not tested in a slicer or printed in these sessions. Later, in December 2026, photos showed Aurix ring designs printed as resin wax models, and the designs were cast for real clients.

### Marketplace and interface

| Problem | Fix or outcome |
|---|---|
| The marketplace page was blank at first | Part of it sat inside a hidden container, so it was moved |
| I couldn't get back after opening a design | Added a back button and browser Back support |
| A popup lacked a clear close button | Added a × button |
| Bad thumbnails left an endless loading effect and a broken icon | Showed a blank card |
| One sample design rendered oddly | Removed it. I hadn't named which one, so the AI chose |
| Listings were saved only in my browser because the database table didn't exist | A database migration was written; it still had to be applied |
| Login fields were too narrow | Fixed the styling |

### Deployment and tools

| Problem | Fix or outcome |
|---|---|
| Vercel couldn't import the shared repository, and a preview was blocked by team access | Later deployed from my own Vercel account |
| My terminal couldn't find `npx`, PowerShell blocked scripts, and I wasn't logged in | Refreshed the terminal path, used `npx.cmd` and logged in |
| One deployment uploaded old files because an export step failed | The AI caught it, exported again and redeployed |
| The live site was behind a Vercel login page | This was a security setting left for me to change |
| The app pointed to a Supabase project that wasn't on my account, and mine was paused | I chose to switch to mine, which first had to be restored |

### Research

| Problem | Fix or outcome |
|---|---|
| A market chart was misleading and some chart labels overlapped | Corrected; one label still touched a line |

**Lessons:** a passing check only covers what it tests. After deploying, confirm that the new files went out.

## Week of Nov 2–8: Selling features, accounts and reliability

**Built:** seller dashboard, demo checkout, order statuses, reviews, profiles, contact sharing, notifications, email system and password reset.

| Problem | Fix or outcome |
|---|---|
| The app needed to use the restored database and correct live-site addresses | Updated the project details and sign-in redirects |
| Network errors switched the app to demo mode, and a price column was missing | Removed that fallback and added the column |
| Email confirmation was part of sign-up | Removed it so new users sign in immediately |
| Menu buttons and the status box didn't fit on screen | Wrapped and then reorganized the menu |
| Sign-in failed silently | Changed the sign-in code and added status messages |
| The Sell tab stayed on "Loading" | Loaded sections separately, with time limits and error messages. The first change didn't establish the cause |
| I couldn't see marketplace designs | The AI couldn't reproduce it. Sample designs now show immediately and slow requests time out |
| Publishing didn't work | A stuck browser tab blocking the others was identified as the likely cause and reproduced in a test. The blocking step was removed; not confirmed on my account |
| Some inputs were white or hard to read | Fixed the styling |
| Older sample orders showed the wrong status | Displayed them as delivered |
| Signed-in users could write fake order records | Restricted order creation to checkout and ran database tests |
| An edit damaged `$$` markers in a database file | The AI noticed and fixed it before applying the file |
| The AI reported exposing my Supabase `service_role` key in chat | It told me to replace the key. [Confirm whether you did] |
| Emails couldn't be sent without my SendGrid account and key | Setup steps were provided. [Say whether delivery now works] |

**Lessons:** show errors instead of endless loading. Keep "likely cause" separate from "confirmed cause". Protect orders in the database, not only on the screen.

## Week of Nov 9–15: Review and customer research

**Built:** a list of past problems, surveys for jewelers and buyers, interview questions and a Google Form script.

| Problem | Fix or outcome |
|---|---|
| The first survey had 40 questions and needed too much typing | Made a shorter, mostly multiple-choice version |
| The Google Form script had not been run by the AI | I was given steps to run it. [Say whether you did] |
| Diamond prices in the app are placeholders, not market prices | Explained the formula; no price feed was added |

**Lesson:** a shorter survey asks less of the people answering it.

## Week of Nov 16–22: Payments, subscription and pitch deck

**Built:** Stripe card payments, a $20/month subscription for STL export, and a 10-slide pitch deck. Payments were tested without real money.

| Problem | Fix or outcome |
|---|---|
| The AI said my Supabase project no longer existed, but I could still sign in | It withdrew the warning; the cause wasn't confirmed |
| An install command was unsupported, and PowerShell blocked a script | Used `npx.cmd` |
| A database update went to a local test database | Added `--remote` |
| Free orders were disabled before PayPal worked | The change had been left where it ran automatically; nobody could buy for a while |
| I saved placeholder text as payment keys | Entered real values, later using a website form for Stripe |
| I tried to use a stand-in payment button | The AI explained it was fake and reloaded the page |
| PayPal couldn't give the on-page card form I wanted | Moved to Stripe |
| I couldn't find the right Stripe keys | Located the public key and created a new secret key |
| The first Stripe payment failed because of the AI's code | The log identified an unsupported setting; fixed on the server and then the page |
| A GitHub push didn't update the live site | Deployed directly to Vercel |
| A Supabase link was wrong | Used the Secrets item in the menu |
| Stripe's test button didn't offer a usable test | Tested a payment on the site |
| Keys were in a project text file, and a screenshot showed a test secret | Kept the file out of GitHub and deleted it. [Say whether you replaced the screenshot secret] |
| Subscribing failed with "Permission denied" | Created a key with broader permissions |
| I saw 16 slides while the saved deck had 10 | The cause wasn't confirmed |
| Feedback screenshots on one slide had small text | Kept them together as I wanted and noted the limitation |
| Replacing slide 9 removed next steps and risks | The AI warned me about the omission |

**Lessons:** run the real flow, read the logs, and check permissions when adding a feature.

## Week of Nov 23–29: Status check and planning

**Worked on:** the live-site link, competitive advantage, running costs, development value and pricing.

| Problem | Fix or outcome |
|---|---|
| My Supabase project's address stopped resolving, affecting sign-in, orders and payments | **No fix recorded as of Nov 29.** The project may be paused or deleted |
| Cost and price figures depend on unverified assumptions | They need checking and testing with customers |

**Lesson:** check that outside services are running before a demo.

## Still open

- Restore or replace the Supabase connection.
- Confirm that exposed keys have been replaced.
- Set up live payments. Seller payouts, refunds and disputes aren't built.
- The subscription popup can be bypassed because the STL is built in the browser.
