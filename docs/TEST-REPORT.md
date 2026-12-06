# Inkwell (P05) — test report

Run on 7 Dec 2026.

## 1. Backend tests — live Supabase database (81 / 81 passed)

Run inside the real `Inkwell-Development` database, signing in as each role (anonymous reader, writers, reviewers, editor, tester) so row-level security and every workflow function were exercised exactly as the website calls them. The whole run was rolled back afterwards, so it left no data behind.

| # | Story | Check | Result |
|---|---|---|---|
| 1 | Setup | Wrong editor code rejected | Pass |
| 2 | Setup | Editor invite code grants editor role | Pass |
| 3 | P05-US01 | Guidelines readable publicly (4 sections) | Pass |
| 4 | P05-US01 | Genres, word limit, formatting, originality present | Pass |
| 5 | P05-US13 | Anon can read current theme & deadline | Pass |
| 6 | P05-US10/11 | Magazine lists the 10 accepted workbook pieces | Pass |
| 7 | P05-US10 | Each piece has title, author, genre | Pass |
| 8 | P05-US15 | Magazine follows issue order | Pass |
| 9 | P05-US11 | Editorial note under 150 words | Pass |
| 10 | Security | Anon cannot read submissions table | Pass |
| 11 | P05-US02 | Anon cannot submit | Pass |
| 12 | P05-US03 | Asha (seed) sees only her 4 pieces | Pass |
| 13 | P05-US08 | Asha sees S001 decision + note | Pass |
| 14 | P05-US02 | Empty title -> error | Pass |
| 15 | P05-US02 | Missing genre -> error | Pass |
| 16 | P05-US02 | Missing link -> error | Pass |
| 17 | P05-US02 | Non-Google link -> error | Pass |
| 18 | P05-US01 | Poetry > 40 lines rejected | Pass |
| 19 | P05-US02 | Valid submission created with status Received | Pass |
| 20 | P05-US02 | New reference continues workbook numbering | Pass |
| 21 | Security | Writer cannot update status directly | Pass |
| 22 | Security | Writer cannot assign reviewers | Pass |
| 23 | P05-US03 | Writer A sees only own 2 submissions | Pass |
| 24 | P05-US03 | Writer B sees none of other writers' | Pass |
| 25 | P05-US02 | Reviewer account cannot submit | Pass |
| 26 | P05-US04 | Reviewer queue empty before assignment | Pass |
| 27 | Setup | Workbook Faculty Editor has editor role | Pass |
| 28 | P05-US04 | Same reviewer twice rejected | Pass |
| 29 | P05-US04 | Non-reviewer rejected | Pass |
| 30 | P05-US04 | Assigning two reviewers -> Under Review | Pass |
| 31 | P05-US04 | Cannot re-assign once Under Review | Pass |
| 32 | P05-US04 | Seed S003 (Received) assigned -> Under Review | Pass |
| 33 | P05-US09 | Editor sees author name | Pass |
| 34 | Security | Editor cannot bypass RPC via direct UPDATE | Pass |
| 35 | P05-US04 | Reviewer queue shows only its 1 assigned piece | Pass |
| 36 | P05-US09 | Reviewer cannot read submissions table (author hidden) | Pass |
| 37 | P05-US09 | Reviewer cannot read other profiles | Pass |
| 38 | P05-US05 | Score 6 rejected | Pass |
| 39 | P05-US05 | Missing criterion rejected | Pass |
| 40 | P05-US05 | Score 0 rejected | Pass |
| 41 | P05-US04 | Cannot review unassigned piece | Pass |
| 42 | P05-US05 | Duplicate review rejected | Pass |
| 43 | P05-US04 | Dev Nair (seed) has S002 + S003 open in queue | Pass |
| 44 | P05-US05 | Seed S002 becomes Reviewed after 2nd review | Pass |
| 45 | P05-US05 | No average shown after only one review | Pass |
| 46 | P05-US07 | Decision blocked before both reviews | Pass |
| 47 | P05-US05 | Average shown after both reviews (expect 4.50) | Pass |
| 48 | P05-US05 | Seed S001 average from workbook reviews (expect 4.13) | Pass |
| 49 | P05-US07 | Dashboard sorted by average, highest first | Pass |
| 50 | P05-US08 | Decision note >= 100 words rejected | Pass |
| 51 | P05-US08 | Empty decision note rejected | Pass |
| 52 | P05-US07 | Invalid decision rejected | Pass |
| 53 | P05-US07 | Decision sets Accepted / Revise / Declined | Pass |
| 54 | P05-US10 | Cannot publish a Revise piece | Pass |
| 55 | P05-US08 | Writer sees decision and note | Pass |
| 56 | P05-US09 | Writer cannot see reviewer identities | Pass |
| 57 | P05-US10 | Publish issue publishes newly accepted pieces | Pass |
| 58 | P05-US10 | Published piece appears in magazine (11) | Pass |
| 59 | P05-US15 | New piece placed at end of issue order | Pass |
| 60 | P05-US14 | Anon cannot comment | Pass |
| 61 | P05-US14 | Cannot comment on unpublished piece | Pass |
| 62 | P05-US14 | Signed-in comment awaits moderation | Pass |
| 63 | P05-US14 | Pending comment not public | Pass |
| 64 | P05-US14 | Reader cannot approve comment | Pass |
| 65 | P05-US14 | Approved comment appears publicly | Pass |
| 66 | P05-US11 | Editorial note >=150 words rejected | Pass |
| 67 | P05-US13 | Submission form closed after deadline | Pass |
| 68 | P05-US13 | New theme becomes current & visible | Pass |
| 69 | P05-US13 | Submissions reopen under new theme | Pass |
| 70 | P05-US06 | Writers cannot see QA test cases | Pass |
| 71 | P05-US06 | Writer cannot record test result | Pass |
| 72 | P05-US12 | Signed-in user sees role test scripts (Writer: 4) | Pass |
| 73 | P05-US12 | Writer can submit test feedback | Pass |
| 74 | P05-US12 | Writer cannot set Jira key / status | Pass |
| 75 | P05-US06 | Tester sees 12 test cases | Pass |
| 76 | P05-US06 | Pass without actual result rejected | Pass |
| 77 | P05-US06 | Results recorded as Pass/Fail | Pass |
| 78 | P05-US06 | Tester logs defect with Jira key | Pass |
| 79 | P05-US12 | Tester cannot read others' feedback | Pass |
| 80 | P05-US12 | Editor adds improvement to backlog | Pass |
| 81 | P05-US12 | Writer cannot add backlog items | Pass |

## 2. Front-end tests — real Chrome browser (60 / 60 passed)

The page was driven in Chrome (desktop 1280px and phone 375px). The test workspace cannot reach Supabase over the network, so the Supabase library was replaced with an in-browser stand-in that follows the same rules as the database above. This proves the screens, forms, validation and role navigation; the live connection is proved by the first sign-in on your Netlify site.

| # | Story | Check | Result |
|---|---|---|---|
| 1 | US10/US11 | Magazine shows the 10 workbook pieces | Pass |
| 2 | US10 | Card shows genre, title and author | Pass |
| 3 | US13 | Hero shows theme and deadline | Pass |
| 4 | US11 | Editorial note shown | Pass |
| 5 | US10 | Genre filter narrows to Poetry (3) | Pass |
| 6 | US10 | Reader view shows text and Google Docs link | Pass |
| 7 | US14 | Signed-out reader is asked to sign in to comment | Pass |
| 8 | US01 | Guidelines list genres, word limit, formatting, originality | Pass |
| 9 | US02 | Submit page requires sign-in (redirects to sign-in) | Pass |
| 10 | US10 | Phone (375px): no sideways scrolling | Pass |
| 11 | US10 | Phone: body text ≥ 16px | Pass |
| 12 | Auth | Wrong password shows clear error | Pass |
| 13 | Auth | Writer signs in and sees Submit in nav | Pass |
| 14 | Roles | Writer nav has no Editor desk / queue | Pass |
| 15 | US03 | My submissions lists Asha's 4 pieces with status | Pass |
| 16 | US08 | Decision note shown with decision | Pass |
| 17 | US02 | Empty form shows field errors (title, genre, link, originality) | Pass |
| 18 | US02 | Non Google Docs link rejected | Pass |
| 19 | US01 | Poetry over 40 lines blocked | Pass |
| 20 | US02 | Valid submission lands in My submissions as Received (S013) | Pass |
| 21 | US03 | Another writer can't see Asha's submission | Pass |
| 22 | Roles | Writer blocked from Editor desk | Pass |
| 23 | Auth | Editor lands on Editor desk | Pass |
| 24 | US04 | New submissions tab lists Received pieces (S003, S013) | Pass |
| 25 | US09 | Editor sees author name | Pass |
| 26 | US04 | Same reviewer twice is blocked | Pass |
| 27 | US04 | Assigned piece moves to In review (Under Review) | Pass |
| 28 | US05 | Dashboard shows S001 average 4.13 from workbook reviews | Pass |
| 29 | Auth | Reviewer lands on My queue | Pass |
| 30 | US04 | Queue shows only Dev's assigned open pieces | Pass |
| 31 | US09 | No author names anywhere in the queue | Pass |
| 32 | US09 | Score dialog hides author | Pass |
| 33 | US05 | Can't submit without all four scores | Pass |
| 34 | US05 | Review saved; piece moves to Reviewed by you (seed S001 + new) | Pass |
| 35 | US07 | Dashboard sorted by average: new piece (4.75) first | Pass |
| 36 | US05 | Decision view shows both reviewers' scores | Pass |
| 37 | US08 | Note of 100+ words blocked | Pass |
| 38 | US07 | Status changes to Accepted | Pass |
| 39 | US10 | Newly accepted piece appears on magazine (11) | Pass |
| 40 | US14 | Signed-in comment shows as awaiting moderation | Pass |
| 41 | US14 | Pending comment hidden from public | Pass |
| 42 | US14 | Approved comment appears on the piece | Pass |
| 43 | US15 | Print layout created with pieces in issue order | Pass |
| 44 | US15 | Word document downloads | Pass |
| 45 | US11 | Editorial note of 150+ words blocked | Pass |
| 46 | US13 | New theme announced on the portal | Pass |
| 47 | US10 | Magazine still shows last published issue | Pass |
| 48 | US13 | Submission form closed after deadline | Pass |
| 49 | US12 | Writer sees the Writer test script | Pass |
| 50 | US12 | Feedback needs an ease rating | Pass |
| 51 | US12 | Feedback saved and listed for the writer | Pass |
| 52 | US12 | Editor sees the feedback | Pass |
| 53 | US12 | Top improvement added to backlog with Jira key | Pass |
| 54 | US06 | Tester sees 12 test cases | Pass |
| 55 | US06 | Pass without actual result blocked | Pass |
| 56 | US06 | Pass and Fail recorded | Pass |
| 57 | US06 | Defect logged with Jira key | Pass |
| 58 | US06 | Jira import CSV has Summary/Issue Type=Bug | Pass |
| 59 | UI | Dark mode toggles | Pass |
| 60 | UI | No JavaScript errors during the run | Pass |

## 3. Cover image update (7 Dec 2026)

Optional cover images were added (not part of the P05 stories; requested by the team for the look of the portal).

Backend checks (live database, rolled back): 12 / 12 passed — public `covers` bucket with a 2 MB limit; only writers can upload; odd file names rejected; uploaded cover saved with the submission; cover optional; writers can change their own cover only; unknown external image links rejected; a writer cannot reuse another writer's upload; sample pieces have covers; reviewer queue returns covers without author details.

Browser checks: 72 / 72 passed (the 63 earlier checks plus 9 cover checks) — cards and reading view show covers; fake image files rejected; preview before sending; upload saved with the submission; thumbnails in My submissions; switch back to the default image; upload a new cover later; reviewer dialog shows the cover.
