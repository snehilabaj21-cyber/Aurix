# Week 1 Build Log: From a Written Guide to a Working Ring Studio

**Author:** Aarya Kanitkar | **Week:** Oct 12–18, 2026 | **Project:** Aurix

## What I built

This week Aurix went from a written build guide to a working website and a shared code repository. I worked with an AI coding assistant. The guide held descriptions and no code, so the AI wrote the site from those descriptions.

The result was a 3D ring designer that ran in the browser. It offered ten stone cuts sized by carat, several prong and bezel settings, hidden and classic halos, small pavé stones on the band, four band profiles, ring sizes and seven metals. As a design changed, the site showed a price, an estimated metal weight and a check for casting problems, such as a prong that was too thin. It could also prepare an STL file (a 3D file used for printing), take a studio photo, make a spec sheet and copy a link that carried the design. A storefront view showed how a customer might see the ring.

There was also a text box for requests such as "2.5ct emerald cut, platinum, hidden halo". It is important to describe it accurately: it was a keyword reader running in the browser, not a real AI model. The metal and diamond prices were rough placeholders, and the weights were estimates from the 3D model.

I then asked for three improvements.

- **Stone rotation.** A slider turned the stone together with its setting and halo from -90° to 90°, with quick buttons for north-south and east-west. The band stayed still.
- **Engraving.** Up to 24 characters appeared inside the band and updated as I typed. It was a painted layer, not cut into the metal, so it was not part of the STL file or the metal weight.
- **Realistic and colored stones.** The site gained ten stone types, including sapphire, ruby and emerald. Each used its own density, so stones of equal carat weight differed in size.

On the team side, I connected to a teammate's GitHub repository, asked for design guidelines based on a similar jewelry website, and pushed the application code. My teammate added a product requirements document describing goals, users and features that were not yet included.

## Unique things I tried

**Building from a description.** Instead of starting with code, I gave the AI a guide and asked for the whole site. This tested how much a clear written description can drive a first version. It also meant that the AI made many detailed choices that I needed to see on screen before I could judge them.

**Improving by looking.** For the stones, my request was about appearance: realistic, with accurate color. The first attempt looked washed out. The AI then made the colors deeper, and finally gave the stones their own high-contrast reflections, separate from the metal. The idea was that gems look mostly dark with bright flashes. The final version looked more like cut stones, but it was still a real-time approximation and not a photograph.

**Using physical properties.** Carat is a measure of weight. Using each gem's density meant the design did not treat every colored stone like a diamond. Prices per carat remained placeholders.

**Designing from a reference without copying its name.** The build guide mentioned an existing company. The site used the name Aurix, and the company's name was left out of the brand.

## What broke along the way, and how we fixed it

**The test server was not listening.** During the first browser test, the page's local server was not running. The AI restarted it and continued testing.

**The preview was hidden.** The ring could not be judged properly while the preview pane was hidden. The AI brought it forward. In other checks, a test ran before the 3D ring had finished rebuilding, so the engraving first appeared to be missing. Checking again showed that it existed.

**The engraving was hard to see.** The default camera showed only part of the inner band. I had to tilt the view and look through the finger hole. Long text also shrank to fit, and very narrow bands made it small.

**The stones did not look real.** Sapphire looked pale, and later the colored stones looked pastel while the diamond looked milky. The reflections and colors were revised until sapphire, ruby, emerald and diamond looked closer to cut gems. Several other colors had not been viewed closely.

**Git was not ready.** My folder was not at first connected to Git, and a commit needed an author name. The AI cloned or linked the folder and set the author details for this repository only. The repository already held two design files, so the application was added on top without overwriting them.

**The branches were confusing.** The first design files went to a branch named `design-guidelines`, which GitHub treated as the default. We created `main` for ongoing work. The app was added to `main`, while GitHub's front page could still show the older default branch. The branches later had to be kept in step by merging.

**The design guidelines were not applied automatically.** When the app was first pushed, the AI had not read the repository's two design files. Having guidelines in the same repository did not mean the screens followed them. The AI said this and offered to restyle the site.

## What I learned

*The lessons below are suggested wording to edit in my own voice.*

- A detailed description can produce a broad first version, but I still have to inspect the choices it leads to.
- Visual requests need visual checks. A feature could exist in the code and still be hidden or look unconvincing.
- It matters to label things honestly. A keyword reader is not an AI model, a painted engraving is not cut metal, and placeholder prices are not quotes.
- A shared repository needs an agreed main branch from the start.
- A test only covers what it exercises. Every stone and setting combination loaded without errors, but the STL download, studio photo, storefront view and phone layout had not all been tested after the first build.

**Left for later:** check real prices and weights, test exported files, view the remaining stone colors and add user accounts.

<!-- pagebreak -->

# Week 3 Build Log: Printable Designs, a Marketplace and a Public Deployment

**Author:** Aarya Kanitkar | **Week:** Oct 26–Nov 1, 2026 | **Project:** Aurix

## What I built

This was a broad week. I fixed the ring geometry, improved STL export, added products, created a marketplace and login page, worked on deployment, and researched the business. Work in the shared repository included my teammate's Supabase account and saved-design code.

- **Safer export.** The app checked each solid before downloading an STL. It offered one file enlarged for expected casting shrinkage and another at true size for direct printing. The file was oriented so it sat upright on the build plate.
- **New products.** Besides rings, users could make pendants and bracelet name plates with raised lettering, shapes and typefaces.
- **Marketplace.** Users could browse, search, filter, sort, like and publish designs. At first there was no payment system.
- **Login page.** I shared a visual reference and asked for a split-screen design in Aurix's style. I also moved and restyled the Sign in button.
- **Research.** The AI helped compare competitors, estimate market size, examine why the product might be possible now, draft discovery-report content and make eight figures. Interviews created by AI were labeled synthetic; they were not real customer evidence.

## Unique things I tried

**Showing the geometry problem.** I uploaded images of the faulty prongs and the shape I expected. This gave a clearer target than words alone.

**Testing many combinations.** The AI varied stone cuts, settings, sizes and rotations. A final geometry sweep covered 1,000 random designs. A new export check was also run across 340 designs. For lettering, all 66 tested characters were checked in three typefaces.

**Hostile marketplace input.** Listing text containing code and a fake image address was tested. The text appeared as plain text and did not run.

**Checking market claims.** The sizing work used a downloaded Census file to replace an assumption about self-employed jewelers. At $20 a month, the resulting model for small US jewelers was about $22,000 to $345,000 in annual revenue. This remained a model with assumptions. A test of the "why now" claim supported only a narrow version, not the broad one.

## What broke along the way, and how we fixed it

**Prongs cut through the stone.** The balls at their tips also floated away. The old prongs were straight posts that passed through the lower stone. They were rebuilt to follow its outline, bend over its edge and end in rounded tips.

**Deeper testing found more collisions.** Rotated stones, thick prongs, bezels, halos and rails had problems on some shapes. The AI corrected their positions and outlines. One intermediate AI fix created invalid numbers that its overlap check missed, because those values slipped past the comparisons. It added a direct check and removed the cause. The final sweep had no errors, apart from allowing one 0.05 mm heart-prong overlap.

**Some STL meshes were broken.** Certain straight-edged cuts made triangles with no area and open edges. Redundant outline points were removed, and a fallback fixed a small heart bezel case. Export now stopped if the app's mesh check failed. The files were not tested in a slicer or printed in these sessions, so this did not prove that they would print successfully. Small halo and pavé stones also did not have pockets in the metal.

**Lettering failed in places.** A rounded plate and letters including `f` and `g` produced bad geometry. These were fixed and retested. Some text-reading rules also lost characters during editing and were rewritten.

**The marketplace was blank.** Its section sat inside a hidden part of the page. Moving it made the cards appear. I then found that I couldn't return after opening a design, so we added a back button and browser Back support. We also added close buttons and fixed endless loading effects on bad thumbnails. One odd-looking sample was removed; because I hadn't named it, the AI chose the sample.

**Listings weren't shared.** The database table did not yet exist, so the site used browser-only demo storage. A migration was prepared for later application.

**Login fields were too narrow.** They had not picked up the full-width style. This was corrected, and wrong-password behavior and layout controls were checked. A real successful login was not tested then.

**Deployment had several barriers.** The shared repository belonged to another GitHub account, and a Vercel preview was blocked by team access. My terminal also missed the newly installed Node tool, PowerShell blocked scripts, and Vercel and Supabase needed login. We refreshed the terminal path, used `npx.cmd`, logged in and deployed under my own Vercel account.

**The wrong files went live once.** An export step failed, so the first upload used old files. The AI caught this, exported the files again and redeployed after checking them. Vercel's login protection still prevented public viewing at that stage.

**The database target was wrong or unavailable.** The app pointed to a project not on my account, while my own project was paused. I chose to switch to mine. The restore had to happen in the Supabase dashboard before setup could continue.

**Research figures were misleading or crowded.** Bars in one market chart appeared to hang the wrong way, and some labels overlapped. The AI corrected the main chart problems, while noting that one label still touched a line.

**Some research numbers needed correction.** The AI noticed that an earlier share should have been 86%, not 87%, and corrected it before continuing. Its other rough market estimates also used different assumptions, so they should not be compared as if they measured the same thing. The report draft was estimated to be longer than the 12-page limit.

## What I learned

*The lessons below are suggested wording to edit in my own voice.*

- A 3D ring can look reasonable while its geometry is unusable. Visual and mesh checks find different problems.
- Even a test needs testing: invalid numbers escaped the first collision check.
- A successful deployment message does not prove that the intended files went out.
- Demo storage can make a shared feature appear ready when its database is not.
- Business results are only as reliable as their data and assumptions. Synthetic interviews can suggest questions, but cannot show what real customers think.

**Left for later:** test real accounts, restore the database, interview customers and verify research sources.

<!-- pagebreak -->

# Week 4 Build Log: Seller Tools and a More Reliable Live Site

**Author:** Aarya Kanitkar | **Week:** Nov 2–8, 2026 | **Project:** Aurix

## What I built

This week turned the marketplace into a fuller demo shop and addressed failures found while using it. I added a cart, checkout and orders without real payment. Sellers received a dashboard with their listings, sales and statistics. They could edit or remove listings, keep drafts and update order status. We also added reviews, seller profiles and notifications. Every design was given a price.

I added a private profile page for a phone number and mailing address. Later, I asked for sellers to see these details. The design made sharing optional: the box was unticked at checkout, showed what would be shared, and attached a copy only to that order. A seller could not browse the buyer's private profile.

We also built email notifications for orders, sales, deliveries, reviews and new accounts, along with a forgot-password flow. The code and database triggers were deployed, but delivery through SendGrid still required my account, verified sender and private key. This distinction matters because a successful database test does not mean an email reached anyone.

Other work included reorganizing the top menu for desktop and phone screens, connecting the live-site address to account redirects, and pointing the app to the restored Supabase project.

## Unique things I tried

**Temporary database tests.** The AI created test users and listings inside a database transaction, checked the rules, then rolled everything back. This tested whether one user could see another's profile, whether sellers could see only their own sales and whether someone could write a fake order directly. The test left no test accounts or orders behind.

**Contact snapshots.** A seller received only the details the buyer chose to share with that order. If the buyer changed their profile later, the order's earlier contact copy did not change. This kept the shared information separate from the private profile.

**Hostile email text.** Design titles, names and comments containing code-like text were put through the email templates. The text was escaped, meaning it was displayed as text instead of being treated as code.

**Simulating a stuck request.** To test loading behavior, one request was made to fail and another never answered. This showed whether a page could give up after a time limit and still display the parts that worked.

**Recreating a stuck browser tab.** The sign-in library made tabs take turns. The AI held that lock to imitate one stuck tab. In that test, the older version waited, while the changed version answered quickly. This was stronger than only reading the code, but it still did not prove that my account had experienced exactly the same cause.

## What broke along the way, and how we fixed it

**The live site and database did not match.** The app was updated to use the restored project, and the account site address and redirect links were changed to the live Vercel site. A missing price column was added. We also stopped network errors from silently switching the app to demo mode, which had hidden the real failure.

**The menu did not fit.** Buttons overflowed and the status box could leave the screen. First the menu was allowed to wrap. It was then grouped into dropdowns with a phone menu. Some number, phone and publishing inputs were also hard to read, so their styles were corrected.

**Sign-in could fail without a message.** The sign-in listeners were separated, and the page gained a signing-in state and slow-server message. We also removed email confirmation so new users could sign in immediately.

**The Sell tab stayed on "Loading".** Its listings, sales, profile and likes were changed to load separately. Slow parts timed out, and errors named the part that failed. A simulated failure confirmed that the dashboard could then appear. The first work did not establish the real cause of my original screenshot.

**The marketplace looked empty to me.** The AI could not reproduce the problem. It changed the page to show sample designs immediately, replace them with shared listings when they arrived, abandon slow requests and retry on the next visit. This improved failure handling without claiming that the original cause was proven.

**Publishing did not work.** A browser-tab lock was identified as a likely cause and reproduced in a controlled test. The app stopped waiting on that lock, and publishing gained a timeout message. The result had not been confirmed on my real account when it was reported.

**Sample order status was wrong.** Some featured-design orders predated the new status field. The app was changed to show them as delivered.

**Users could create fake orders.** Signed-in users could write order records directly, which could place fake sales and contact details on a seller's dashboard. Direct writes were blocked so orders had to go through checkout. Follow-up tests also checked drafts, buying one's own listing, duplicate orders and cross-user privacy.

**A SQL file was damaged during editing.** The editing step changed `$$` markers to `$`, which would have broken the database function. The AI noticed, repaired the file and checked it before applying it.

**A private key was exposed.** The AI reported that it had exposed my Supabase `service_role` key in chat. That key can bypass database access rules. It told me to replace it. I do not have a record in this log confirming that it was replaced.

## What I learned

*The lessons below are suggested wording to edit in my own voice.*

- Endless loading is a poor error message. Time limits and separate loading help users see what still works.
- A fix can make an app safer without proving the original cause. "Likely" and "confirmed" should stay separate.
- Hiding a button is not enough to protect data. The database itself must refuse actions a user shouldn't perform.
- Private information should be shared only when needed and with a clear choice.
- Tests that roll back can check important database rules without leaving fake data.
- A deployed email system, a queued email and a delivered email are three different stages.

**Left for later:** try a real signed-in order with shared details, finish SendGrid delivery and password-reset setup, and confirm the exposed key has been replaced.

<!-- pagebreak -->

# Week 6 Build Log: Payments, Subscriptions and a Pitch Deck

**Author:** Aarya Kanitkar | **Week:** Nov 16–22, 2026 | **Project:** Aurix

## What I built

Aurix's shop had been a demo that created orders without charging. This week I added payment flows in Stripe's test mode, so no real money moved.

- **Card checkout.** A Stripe card form appeared on my page. A server function recalculated the cart price from the database and created the order only after Stripe confirmed payment. The old free-order path was disabled.
- **A $20 monthly subscription.** STL export now required a plan. Signed-out users were asked to sign in. Signed-in users without a plan saw a subscription window. Subscribers could download files, and their account menu linked to plan management.
- **Pitch deck.** I turned a 6-slide MVP deck into a 10-slide deck reflecting the updated website. I included feedback from a text message and three emails, keeping the screenshots together on one slide.

The payment work was two code commits with about 535 added lines, including a server function and four database migrations. A test card payment succeeded, Stripe's webhook delivery showed success, and after a test subscription the STL file downloaded. I did not record a cancellation test.

## Unique things I tried

**Two reports, one order.** The browser and Stripe's webhook, an automatic message to the server, could both report one payment. The database locked the checkout record and checked whether its order existed. This was designed to prevent duplicates, but the two reports were not deliberately tested at the same moment.

**The server controlled money and access.** It set the price, rejected a mismatched amount and was the only part allowed to record paid subscription status.

**Learning as a non-developer.** I told the AI that I didn't know how to code. It changed from terminal instructions to a website form for saving keys, then guided me one step at a time using my screenshots.

## What broke along the way, and how we fixed it

**PayPal was the first attempt.** I asked for card, PayPal and Venmo, so the AI chose PayPal. One suggested install command was unsupported and PowerShell blocked a script, so we used `npx.cmd`. A database update first went to a local test database; adding `--remote` targeted the real project.

**Free orders were disabled too early.** The change was in a separate file but left in the folder applied automatically. It ran before PayPal was ready, so nobody could buy for a while.

**Examples became real settings.** I copied placeholder text such as `your_id` into the key settings. The AI checked the live server response and found it. Later, entering real Stripe values through the Supabase website helped after another placeholder was saved.

**A preview button was fake.** The AI used stand-in buttons to show the layout. I tried to click the card button to enter details, but it did nothing. The AI explained and reloaded the page.

**Sign-in raised a false alarm.** The AI said my Supabase project no longer existed after its computer could not find the address. I could still sign in. It withdrew that claim, but its suggested network explanation was not confirmed.

**PayPal did not match my form.** I wanted card fields directly on the page, as shown in a screenshot. The AI said PayPal could only show its pop-up, so we switched to Stripe.

**The first Stripe payment failed.** The AI first suspected my secret key. The server log showed that Stripe accepted the key and that the AI's code used a setting not allowed for this setup. We fixed the server, then found and removed the matching setting in the page code.

**Setup steps went wrong.** Finding the correct keys was confusing. A GitHub push also did not update Vercel, so the AI deployed directly. A suggested Supabase link opened a nonexistent function; the Secrets menu worked. Stripe's test button gave only command-line instructions, so we made a test-mode payment through the site.

**Secrets were exposed to risk.** I saved keys in a text file inside the project. It was kept out of GitHub and I deleted it. One screenshot also showed a test webhook secret.

**Subscription failed.** The log said "Permission denied." My restricted key could handle one-time payments but not everything subscriptions needed. The AI had recommended the limited setup earlier and did not raise the issue when adding subscriptions. A new key with broader permissions fixed it.

**The deck had limits.** I saw 16 slides when PowerPoint reported 10 in the saved deck; we did not confirm why. Fitting all feedback on one slide made email text small. When I asked to replace slide 9 without naming new content, the AI used "How it works" and warned that this removed next steps and risks.

## What I learned

*The lessons below are suggested wording to edit in my own voice.*

- Code that looks complete may fail on the first real flow. Test it and read the log.
- An AI can state a guess too strongly. A real counterexample or server message is better evidence.
- Instructions should match the user's experience; placeholders can easily be copied literally.
- Adding a subscription can require permissions that one-time payment did not.
- Payment systems must handle repeated reports safely.

**Left for later:** activate real payments, add seller payouts, refunds and disputes, test cancellation, and strengthen STL access. Because the browser creates the file, a skilled user could bypass the subscription window.

<!-- pagebreak -->

# Final Reflection: When AI Was Confidently Wrong

## Main case: a payment setting that didn't work

**What happened.** While we moved Aurix's card payments to Stripe, the AI wrote code using a setting called `payment_method_types` to limit payments to cards. When I asked for help building on Stripe, it reviewed this integration and listed card payments among the things already in place in the code. It also said the code was not yet deployed. It did not warn me that this setting might fail.

**Why it was convincing.** The explanation was detailed and orderly. It listed the card form, server-side pricing, protection against duplicate orders and an amount check. As someone who doesn't code, I had no way to spot an unsuitable setting by reading that list.

**How we caught it.** After setting up my test keys, I tried a payment. The card form loaded, but the payment failed, and I sent the AI a screenshot. Its first suspect was my secret key. I then opened the server log it pointed me to and sent a screenshot of the message. The log showed that Stripe had accepted my key and that the fault was the setting in the AI's code. My test exposed the failure, and the AI diagnosed the cause from the log.

**How it was fixed.** The AI removed the setting from the server code, and I deployed the change. A second error showed that the page code still used the matching old approach. The AI removed that too. A later test payment succeeded.

## Two other incidents

**"The project no longer exists."** When sign-in failed in the AI's browser, it checked the Supabase project's address and said the project no longer existed on the internet. I could still sign in and open checkout. The AI withdrew the warning. It then suggested a network problem on that machine, but that cause was never confirmed.

**A link to the wrong page.** The AI gave me a direct link for saving a secret in Supabase. It opened a function named "secrets", which didn't exist. My screenshot showed the error. The AI acknowledged its mistake and directed me to the Secrets item in the menu.

## What I learned

*These lessons are suggested wording to edit in my own voice.*

- **Test the real flow.** An AI's review of its own code is not independent proof. Code is not working until the actual action succeeds.
- **Bring back evidence.** Screenshots and logs gave the AI facts to work from. I didn't need to understand the code to report what I saw.
- **Notice the difference between a guess and a finding.** The suspected key problem was a guess. The server's message provided evidence.
- **Trust a counterexample.** Being able to sign in showed that the claim about my project did not match what I was seeing.
- **Check instructions against the screen.** Even a simple link can be wrong. If the page doesn't match the explanation, stop and report it.

In future, I will ask the AI what it has actually tested, what it is assuming and how I can check the result myself. I will run one small test before treating a feature as finished.
