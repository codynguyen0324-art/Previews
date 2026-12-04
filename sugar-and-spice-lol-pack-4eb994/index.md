# Sugar & Spice: your refresh pack (final)

## Make sugarandspicelearningcenter.com open your website (about 10 minutes, in your own domain account)

**What's wrong (checked Dec 3, 2026):**
- `sugarandspicelearningcenter.com` is the address in your email. Its DNS is managed by Wix (nameservers ns*.wixdns.net) and it points at Wix servers, but it returns an error page (503) instead of a website.
- `www.sugarandspicelearningcenter.com` has no DNS record at all, so it shows "site can't be reached."
- Your real site, `sugarandspicelearningcenterpreschool.com`, is hosted on WordPress.com and works.
- Your email works. Its MX record points to Microsoft (`sugarandspicelearningcenter-com.mail.protection.outlook.com`).

**Goal:** anyone who types either version of the short address lands on your current website, and email keeps working exactly as it does now.

> **DO NOT TOUCH:** the **MX** record, any **TXT** records (SPF, "MS=..." verification), or any **CNAME** records starting with `autodiscover`, `selector1._domainkey`, `selector2._domainkey`, `enterpriseregistration` or `lyncdiscover`. Those carry your Outlook email. We change only the two records listed in Step 2.

## Step 1: WordPress.com (you log in, I guide)
1. Log in to WordPress.com, open the Sugar & Spice site, and go to **Upgrades → Domains → Add a domain → "Use a domain I own."**
2. Type `sugarandspicelearningcenter.com` and choose **Connect** (not Transfer). Connecting keeps the domain at Wix.
3. WordPress.com will show the exact DNS records to add, usually two **A** records (`192.0.78.24` and `192.0.78.25`) and a **CNAME** for `www`. **Use whatever values WordPress.com shows on screen**, because those are authoritative.
4. Keep `sugarandspicelearningcenterpreschool.com` as the **Primary** domain. WordPress.com then forwards the short name to it automatically.

## Step 2: Wix (you log in, I guide)
1. Log in to Wix and open **Domains**. Find `sugarandspicelearningcenter.com`.
2. If it's still "connected" to an old Wix site, choose **Disconnect from site** first. This doesn't cancel the domain or your email.
3. Open **Manage DNS records**:
   - **A (Host Records), host `@`:** replace the current values with the two WordPress.com addresses from Step 1.
   - **CNAME, host `www`:** add or replace it with the value WordPress.com gave.
   - Leave **everything else** exactly as it is (see the box above).
4. Save.

## Step 3: Check (5 minutes to 24 hours later)
- [ ] `sugarandspicelearningcenter.com` opens the current site
- [ ] `www.sugarandspicelearningcenter.com` opens the current site
- [ ] A test email to Office@sugarandspicelearningcenter.com still arrives
- [ ] WordPress.com shows the domain as "Active" with SSL (the padlock)

## Notes
- No cost to you. Both domains stay in your accounts, and I never hold your passwords.
- If Wix shows the domain as **expired** or up for renewal, stop and renew it first. Your email depends on it.
- If you'd rather not change anything: at minimum, put the full website address in your email signature so parents don't guess.


## Sugar & Spice Learning Center: Google profile + directories pack (ready to paste)

All text is original and built only from what your own website says. Edit anything you like.

## A. Google holiday hours (Google Business Profile → Edit profile → Hours → Holiday hours)
| Date | Set to |
|---|---|
| Thu Dec 24, 2026 | Closed **[CONFIRM]** |
| Fri Dec 25, 2026 | Closed |
| Thu Dec 31, 2026 | Closed **[CONFIRM]** |
| Fri Jan 1, 2027 | Closed |
| Fri Mar 26, 2027 (Good Friday) | Closed **[CONFIRM]** |
| Mon May 31, 2027 (Memorial Day) | Closed **[CONFIRM]** |
| Mon Sep 6, 2027 (Labor Day) | Closed **[CONFIRM]** |

Regular hours stay as they are: Mon-Fri 6:00 AM - 6:00 PM, Sat-Sun Closed (they match your website).

## B. Business description (711 characters; Google's limit is 750)
> Sugar & Spice Learning Center is a family owned and operated child care center on Land O' Lakes Blvd, serving Land O' Lakes families for over 40 years. We care for children from six weeks to twelve years old: infants, toddlers, twos, preschool, Florida's free VPK program, and before and after care with summer camp. We provide before and after care for Connerton, Sanders, Pine View and Lake Myrtle Elementary and Pinecrest Academy. Our classrooms use the Creative Curriculum, and every teacher is trained in First Aid and CPR. We're a Sunshine Stars provider and work with the Early Learning Coalitions of Pasco & Hernando and Hillsborough. Open Monday-Friday, 6 AM to 6 PM. Schedule a tour online or call us.

## C. Services (Edit profile → Services; add only the ones you offer)
- Infant care (6 weeks+)
- Toddler & two-year-old program
- Preschool
- VPK (Voluntary Pre-Kindergarten)
- Before & after school care
- Summer camp
- School Readiness / Early Learning Coalition families welcome

## D. Primary and secondary categories
- Primary: **Child care agency** or **Day care center**. Keep whichever you have now if it already shows.
- Secondary: **Preschool**, **Summer camp organizer**

## E. Three Google posts (use one now, one in January, one in spring)
**Post 1, now:**
> Winter break is coming! Pasco schools are closed Dec 21 - Jan 1. We're open our regular hours except Dec 24-25 and Dec 31 - Jan 1 [CONFIRM]. School-age families: ask about full-day care over break. Call (813) 996-3115.
Button: **Call now**

**Post 2, January:**
> Now touring for 2027. Infants through VPK and after care in Land O' Lakes, family owned for over 40 years. Pick a tour time on our Admission page.
Button: **Learn more** → sugarandspicelearningcenterpreschool.com/admission/

**Post 3, spring:**
> Summer camp and fall VPK spots: tour now to plan ahead. Before & after care for Connerton, Sanders, Pine View, Lake Myrtle and Pinecrest Academy families.
Button: **Learn more** → sugarandspicelearningcenterpreschool.com/learning-environments/

## F. Questions & answers you can post yourself on Google
- **Q: What ages do you take?** A: Six weeks to twelve years, including VPK and before/after care.
- **Q: Do you accept School Readiness / VPK?** A: Yes. We work with the Early Learning Coalitions of Pasco & Hernando and Hillsborough. Apply at familyservices.floridaearlylearning.com.
- **Q: Which schools do you serve for after care?** A: Connerton, Sanders, Pine View and Lake Myrtle Elementary and Pinecrest Academy. *(Transportation: [CONFIRM whether you provide it])*

## G. Care.com correction (only if 9427 Wellstone Dr is an old listing of yours)
Care.com → Help / Contact us → "Update a business listing." Paste:
> Hello, I'm the owner of Sugar & Spice Learning Center. Your listing "Sugar and Spice Learning Center, LLC" at 9427 Wellstone Dr, Land O' Lakes, FL 34638 shows an address we don't operate from. Our only location is 3508 Land O' Lakes Blvd, Land O' Lakes, FL 34639, phone (813) 996-3115, website sugarandspicelearningcenterpreschool.com, hours Monday-Friday 6:00 AM-6:00 PM. Please update or merge the listing. Thank you, Jennifer Hamill, Owner.

*(Sent by the owner from the office email. I don't contact Care.com for you.)*

## H. Small website touch-ups (optional, 5 minutes in WordPress)
- About page: the Pasco boundary link uses `http://`. Change it to `https://www.pasco.k12.fl.us/planning/page/boundaries`.
- Mission statement: "Child-care" → "child care".
