# Lutz Learning Center: Google listing pack + step-by-step guide (final)

Sources: lutzlearning.com page content (WordPress, read Dec 3, 2026), the Google Maps listing (read Dec 3, 2026), and the FL DCF record mirrored on childcarecenter.us (license C13HI0056, active to May 31, 2027, capacity 175, Mon-Fri 7:00-5:30). **[CONFIRM]** = the school must say yes before it goes live.

## 0. Before you start
- The school signs in to the Google account that manages the listing. The listing looks claimed (Google showed no "Claim this business" link). If nobody knows which account manages it, open business.google.com while signed in to each likely account (office, director, owner). If none of them has it, use "Request access" from the listing.
- Have 10-15 of the school's own photos ready on the office computer.

## 1. Categories
- **Primary:** Preschool (replaces "Private educational institution" as the main category, which becomes secondary or is removed)
- **Additional:** Day care center · Private school · Elementary school · After school program · Summer camp

## 2. Hours
- Mon-Fri 7:00 AM - 5:30 PM, Sat-Sun Closed **[CONFIRM: 5:30 close]**
- Holiday hours, Hillsborough schools: winter break **[CONFIRM the school's own closure days: Dec 24-25? Dec 31-Jan 1?]**

## 3. Website button (your choice)
- If the web person has fixed the site, keep **lutzlearning.com**.
- If it's not fixed yet, temporarily point the button to the clean holding page (link in my email; your web person can copy it to your hosting), or remove the website link until the fix is done. Parents seeing code costs more than having no link.

## 4. Description (729 characters)
Lutz Learning Center has been part of the Lutz community since 1980. Family owned and operated, we offer preschool, Gold Seal VPK, a private elementary program for kindergarten through 6th grade, after-school enrichment, and summer camp. Our project-based curriculum has a strong focus on phonics and individual progress, with quarterly parent-teacher conferences and goal progress reports. After-school families from Lutz Elementary and Sunlake Elementary get transportation, a healthy snack, homework help and clubs such as art, sports, cooking and digital media. We're a nut-free school. Open Monday to Friday, 7:00 AM to 5:30 PM. Parent tours are offered by appointment, weekdays during the 9 o'clock hour. Call 813-949-3484.

## 5. Services
| Service | Text |
|---|---|
| Preschool | Individualized, hands-on learning with a strong phonics focus, quarterly conferences and goal progress reports. |
| VPK (Gold Seal) | Free Florida VPK for children turning 4 by Sept 1. Register with ELC of Hillsborough and with Lutz Learning Center. |
| Private School K-6 | Project-based private elementary, 8:15 AM-2:30 PM. Tuition from $10,500. Shadow mornings 9-11 AM. **[CONFIRM rate]** |
| After School Enrichment | From $280/month. Transportation from Lutz Elementary and Sunlake Elementary, snack, homework help, rotating clubs. **[CONFIRM]** |
| Summer Camp | Weekly or full-summer sessions, 8:30 AM-2:15 PM, meals included. Early Riser and After Party add-ons. |

## 6. Photos (school-owned only, no children's faces without releases)
Outside sign (cover), front entrance, 2-3 classrooms, playground, the elementary wing, a lunch/kitchen shot (they cook from good ingredients, so it's a selling point), the logo.

## 7. Posts
1. **Winter break (now):** "Winter break at Lutz Learning Center: Hillsborough schools are out Dec 21 - Jan 1. [CONFIRM: full-day care for enrolled school-age students on open days; closed Dec 24-25 and Dec 31 - Jan 1.] Questions? Call 813-949-3484."
2. **January - tours for 2027-28:** "Now touring for preschool, VPK and our private K-6 program for 2027-28. Parent tours are weekdays during the 9 o'clock hour, by appointment. Call 813-949-3484 or email Alice@lutzlearning.com."
3. **February - summer camp:** "Summer Camp 2027 registration opens [DATE]. Book weekly or the whole summer; camp runs 8:30-2:15 with meals included. [CONFIRM]"

## 8. Q&A (post from the school account)
1. What ages do you serve? *Preschool through 6th grade, plus after-school and summer camp.* **[CONFIRM youngest age]**
2. Do you offer VPK? *Yes, we're a Gold Seal VPK provider. Children qualify the school year they turn 4 by Sept 1.*
3. Do you pick up from local schools? *Yes, from Lutz Elementary and Sunlake Elementary for After School Enrichment.*
4. How do tours work? *By appointment, Monday-Friday during the 9 o'clock hour. Call 813-949-3484.*
5. Are you nut-free? *Yes, we're a nut-free school, and gluten-free is possible with parent substitutions.*

## 9. Reviews: fair and allowed
The listing shows **zero Google reviews**, while the website has several parent testimonials. Don't copy those onto Google; Google requires reviews to come from the parents themselves.
Send **one** message to **every** family (newsletter or the parent app):
> "If Lutz Learning Center has been good for your family, would you share a few words on Google? It helps other Lutz parents find us: [review link from the listing's 'Ask for reviews' button]. Thank you! - The LLC team"
No gifts or discounts for reviews, and don't ask only the families you think are happy.

## 10. Done checklist
- [ ] Primary category is Preschool, with 5 extra categories added
- [ ] Hours and holiday hours are saved
- [ ] Website button points to a page that works (fixed site or holding page)
- [ ] Description, 5 services, 10+ photos and 1 post are live
- [ ] 5 Q&As are posted
- [ ] Review request has gone to all families
- [ ] School approves, then the invoice is sent


## For Lutz Learning Center's web developer / host (forward as-is)

Observed Dec 3, 2026, as a normal visitor (no login, no scanning):

- `https://lutzlearning.com/`, `/about` and `/contact` all return HTTP 200 with a ~3.1 KB body whose visible text is raw PHP: `add_action('wp_footer', function () { echo '<script>/*! White Label CMS 1.0.0 ... */ ...`.
- The embedded JS defines `loadRemote()` that builds a URL by string concatenation (`"https://nor"+"ediam.com/Ne"+"w_Proliv/api"`) and appends it as a `<script>` to `<head>`. That's an external host not related to the school, and the URL is deliberately split up. **Treat this as an injection.**
- `/wp-json/wp/v2/pages` still returns the real page content (Home modified 2026-11-26; Contact and About modified 2026-10-27), with the same PHP text prepended to the response. That points to a modified PHP file such as the theme's `functions.php`, a mu-plugin, or a fake "White Label CMS" plugin, outputting before WordPress.
- The domain resolves to 79.142.76.49.

Suggested order: take a backup for evidence, then find and remove the injected file or code. Rotate all WP admin, hosting/SFTP and database passwords, remove unknown admin users, and update core, theme and plugins. Then check Google Search Console > Security issues and request a review if flagged.

A clean static holding page (no scripts) is attached as `index.html` if you need something up while you work.
