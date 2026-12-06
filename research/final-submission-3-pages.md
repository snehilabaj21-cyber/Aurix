# Aurix: Four Weekly Build Logs

**Author:** Aarya Kanitkar. Aurix is a browser-based 3D jewelry design tool with a marketplace. I built it with an AI coding assistant. Lessons are suggested wording.

## Week 1 (Oct 12–18): From a guide to a ring studio

**Built:** The AI turned my written build guide into a 3D ring designer with stone cuts, settings, bands, metals, estimated prices and weights, casting checks, STL files (3D files for printing) and spec sheets. I added stone rotation, visible engraving and colored stones, connected a shared GitHub repository and requested design guidelines.

**Unique things tried:** We built from descriptions instead of starting code, then judged it visually. Gem densities made equal-carat stones differ in size. The text box was only a keyword reader, not an AI model. Prices were placeholders, and engraving was not cut into the STL.

**Broke and handled:** The test server stopped listening, so the AI restarted it. A hidden preview and early test made features seem unclear or missing; we rechecked them. Engraving needed a tilted view. Pale, milky stones improved after changing colors and reflections, though not every color was checked closely. Git needed linking and author details. A `design-guidelines` default branch caused confusion; we created `main` for the app. The new app did not automatically follow the design files; the AI explained this and offered restyling.

**Learned:** A feature can exist but be hard to see or unconvincing. Visual work needs visual checks. Loading without errors did not test STL downloads, photos or phone layout.

**AI confidently wrong:** After the first build, the AI reported testing every stone cut and setting with no errors. Later, in Week 3, I saw prongs cutting through a stone and sent pictures. Its test had not shown that the parts fitted correctly. The AI rebuilt the prongs. **Lesson:** "No errors" can mean only that the page did not crash. I also need to look at the result and ask what was checked.

## Week 3 (Oct 26–Nov 1): Printing, selling and deploying

**Built:** We rebuilt prongs, added checked STL export at casting and true sizes, pendants, name plates, a demo marketplace and a login page. I also worked on deployment, market research and discovery-report figures. Shared code gained accounts and saved designs from my teammate.

**Unique things tried:** Reference images showed the prong problem. Tests covered 1,000 geometry combinations, 340 exports, 66 characters in three typefaces, and harmful-looking listing text. Census data replaced one sizing assumption. AI-made interviews were labeled synthetic, not real evidence.

**Broke and fixed:**

- **Prongs:** The prongs (metal claws holding the stone) were straight rods passing through its lower half, with loose balls on top. We reshaped them to run outside the stone, bend over its edge and end in rounded tips.
- **Other overlaps:** We kept prongs turned correctly when the stone rotated, left more space for them on sloped sides, and made halos, support rings and metal rims follow each stone's shape with a small gap.
- **Broken numbers:** One AI fix created these, and its test missed them. The AI removed the cause and added a check for them. In the final test, we left one tiny 0.05 mm overlap on a heart design.
- **3D print files and letters:** For some straight-edged stones, we removed extra outline points that caused holes and flat triangles. Small heart rims now switch to a simpler outline if the edge crosses itself. We also fixed the rounded name plate and letters such as "f" and "g", then retested the characters.
- **Marketplace:** It was blank because it sat inside a hidden part of the page, so we moved it out. We added a back button, made the browser's Back button work and added an X to close pop-ups. Broken preview images now show a blank card. We removed the odd-looking Bezel Cushion Sapphire sample and widened the login boxes.
- **Saved listings:** The database table was missing, so listings stayed in my browser. We wrote the file to create the table; it still had to be run.
- **Going online:** My account lacked access to the team's Vercel setup, so I used my own. We reloaded the terminal's settings, used `npx.cmd` to get past a script block and logged in. When a failed copy step put old files online, the AI copied them again, checked for the new code and uploaded them again.
- **Wrong database:** The app pointed to a project that wasn't on my account. I chose to switch to mine, but it was paused and had to be restarted first.
- **Research:** We corrected chart bars that pointed the wrong way, moved or adjusted overlapping labels, and changed 87% to 86% after rechecking the total. One chart label still touched a line.

**Learned:** Visual and mesh checks catch different faults. STL files were not tested in a slicer or printed in these sessions. Later, in December 2026, photos showed Aurix ring designs printed as resin wax models, and the designs were cast for real clients. A successful deployment must also contain the correct files.

**AI confidently wrong:** After its first repair, the AI said the prongs no longer cut through the stone. It had checked only the round diamond and said other shapes were untested. I asked it to check for more bugs and do a deep test. This found metal still cutting into stones in other settings, including when stones were rotated. The AI fixed these problems and tested again. **Lesson:** A fix that works on one design is not proven for all designs.

## Week 4 (Nov 2–8): Seller tools and reliability

**Built:** We added demo checkout, seller dashboards, drafts, statuses, reviews, profiles, notifications, optional buyer contact sharing, email code and password reset. We improved menus and connected the restored database. Real email delivery still needed SendGrid setup.

**Unique things tried:** Temporary database users tested privacy and order rules, then changes were rolled back. Shared contact details were saved with only that order. We tested hostile email text, requests that failed or never answered, and a simulated stuck browser tab.

**Broke and fixed:** We corrected live-site links, added a missing price column and stopped network errors from switching to demo mode. We fixed crowded menus, unreadable inputs and old order statuses; email confirmation was removed. Silent sign-in gained status messages. Endless Sell-tab loading gained separate requests, time limits and errors; its original cause was not established. The AI could not reproduce my empty marketplace, but improved sample display and retries. Publishing failure was likely caused by a stuck-tab lock, reproduced in testing and removed, but not confirmed on my account. We blocked direct creation of fake orders and repaired damaged SQL before applying it. The AI also reported exposing my private Supabase key and told me to replace it; I have no recorded confirmation here.

**Learned:** Separate likely causes from proven ones. Protect orders in the database, not only on screen. A queued or deployed email is not a delivered email.

**AI confidently wrong:** While checking the stuck Sell tab, the AI said it had ruled out requests being blocked by the sign-in code. Its test had not recreated a stuck browser tab. After I reported that publishing also failed and sent a screenshot showing several tabs, it tested that situation and found that one tab could block the others. It removed the blocking step. It linked this to several failures, but did not confirm the cause on my account. **Lesson:** A test cannot rule out a problem it does not recreate.

## Week 6 (Nov 16–22): Payments and pitch deck

**Built:** We added Stripe card checkout and a $20/month subscription for STL downloads, using test money only. The server checked prices and controlled paid access. I also made a 10-slide pitch deck with user feedback.

**Unique things tried:** Order creation was designed to handle both browser and Stripe payment reports without duplicates, although simultaneous reports were not tested. As a non-developer, I used website forms, screenshots and one-step instructions.

**Broke and fixed:** PayPal setup had unsupported or blocked commands, and a database update went to the wrong target. Free orders were disabled before payments worked. I saved example text as keys and clicked a fake preview button; values were corrected and the preview cleared. PayPal could not provide the card form I wanted, so we moved to Stripe. Finding keys was difficult. GitHub did not update Vercel, so the AI deployed directly. A wrong Supabase link and unhelpful Stripe test button required other routes. We deleted a local key file; a screenshot had also shown a test secret. Subscribing failed because a restricted key lacked permission; a new key fixed it. I saw 16 slides while the saved deck had 10; the cause was unconfirmed. Small feedback text remained a limitation. Replacing slide 9 removed next steps and risks, which the AI warned me about. Card payment, subscription and STL download later worked; cancellation was not tested.

**Learned:** Instructions must fit the user, and new features may need new permissions. Taking real money still needs live setup; payouts, refunds, disputes and stronger STL protection remain unfinished.

**AI confidently wrong:** The AI wrote Stripe code using `payment_method_types`, which did not work in our setup. It later listed card payments as already in the code, although it said they were not deployed. When I tried to pay, the form loaded but payment failed. I sent a screenshot. The AI first suspected my key; I then shared the server log it requested. The log showed that the key worked and the code setting caused the failure. The AI fixed the server. A second error revealed the matching page-code problem, which it also fixed. Payment later succeeded.

**Other incidents:** The AI said my Supabase project no longer existed, but I could still sign in, so it withdrew the claim. It also gave a Supabase link that opened the wrong page. My screenshot exposed the mistake, and it directed me through the menu.

**Lesson:** An AI's review is not proof. Run the real test flow, compare claims with what is on screen, and return screenshots or logs as evidence. Ask what the AI tested, what it assumed and how to check it. I could catch failures without knowing how to code.
