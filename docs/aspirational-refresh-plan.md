# LRBC Website: Shot List & Aspirational Refresh Plan

_Drafted 2026-12-17_

**Goal:** a subtle shift from "who we are" to "who you could be here." Keep all existing information, and keep **Love God · Love Others · Impact the World** verbatim. Real Stevensville faces replace stock photos; copy gains a "you" sentence here and there, with no rewrites.

---

## 1. Error fixes → straight to master ✅ done (commit 7e25fa1)

These are small, low-risk corrections. They go to master before any of the refresh work, and the refresh branch is then rebased on top.

- [x] **Stale sign-up:** Wednesday Ladies (God of Freedom) still says "Sign up November 11 through December 13." Change it to "contact … before January 6" (`src/data/bible-studies.ts:103`).
- [x] **Youth page has no meeting time.** Add "Wednesdays, 6:30–8:30 PM · Grades 6–12 · at the church." This info already exists in the meta, on Visit, and in the bible-studies data.
- [x] **Contact page:** the meta promises address, phone, email and directions, but the page has none of them. Add a small info block.
- [x] **Visit page:** add the address and a Get Directions link, and fix the comma splice "The service starts at 10:00 AM, you are welcome…" (`visit.astro:26`).
- [x] **Alt text that doesn't match the image:**
  - homepage hero (`Hero.astro:9`)
  - contact (`contact.astro:15`)
  - youth (`youth/index.astro:14`)
  - pastors (`pastors.astro:19`)
  - constitution headers
  - pastor cards: "Image of {name}" becomes "Photo of {name}"
- [x] **Keyboard accessibility:** the desktop "About" dropdown only opens on hover. Add `group-focus-within` (`Navbar.astro:65`).
- [x] **Footer:** change "Kid's Sunday School" to "Kids Sunday School" (`Footer.astro:40`), and make the phone and email clickable (`tel:` / `mailto:`).
- [x] **Typos:**
  - stray period in `beliefs.astro:87`
  - missing comma in the homepage welcome paragraph (`index.astro:28`)
  - "Adult Bible training… All ages welcome" contradiction (`bible-studies.ts:184`)
- [x] **Missions:** "the Thomas's" becomes "the Thomases"; switch the remaining `http://` links (CYAK, Facebook) to `https://`.
- [x] **Duplicate meta description** on `/about/constitution`: make it constitution-specific.
- [x] **Confirmed and fixed:**
  - Missions: Stacy Gorton was at Oregon State University in Corvallis (and "returned to Portland" became "moved to Portland").
  - Melissa Mattingly: field is now Florida, zip is now 32771.
  - `pastors/mark.jpeg` was a leftover and has been deleted.

---

## 2. Photos we already have, and where they go

The two watermarked photos (`_CW_1938`, `_CW_2090` — "Anita's Art and Photography") are **out of candidacy**. Parental consent is on file, so photos of children are usable.

| Slot | Current (stock) | Replacement | Notes |
|---|---|---|---|
| Homepage hero | Misty mountain | `1B9A4256`: wide shot from the balcony, worship team plus a full room | Lower third sits under the text gradient. The crowd fills that area well. |
| Love God card | Lone cross | `1B9A4454`: a family singing in worship | Already landscape (≈1.9:1), a near-perfect fit |
| Love Others card | 3 people on a hillside | `1B9A4448`: a man laughing with an older woman during greeting time | Light Christmas garland. Swap it out by summer. |
| Impact the World card | European street crowd | `1B9A3256`: VBS leaders doing motions with kids | Interim pick. A missions/service shot is the real goal (see shot list). |
| Visit header | Two men hugging (faces cropped) | `1B9A4499`: the building straight-on, with the mountains | Shows first-timers what to look for |
| Youth header | Sunset | `1B9A2923`: VBS teen helpers (pyramid on the grass) | 4:1 crop: needs an `object-position` so the faces stay in frame |
| Pastors header | Foggy forest | `1B9A4255` or `_CW_1869`: the congregation in the sanctuary | Portrait source, so also needs `object-position` |
| Contact header | Blank phone | `1B9A4480` or `1B9A4496`: building exterior | Pick whichever differs more from the Visit image |
| Link-preview (OG) image | Logo graphic | `1B9A4281` (two women embracing) or `1B9A4399` (grandma + granddaughter) | Shows up in Facebook posts and text-message previews |
| Bible Studies, Beliefs, Missions, Constitution | Stock | Keep for now | Waiting on new shots (below) |

**Also strong, held in reserve:** `1B9A4399`, `1B9A4281`, `1B9A4236`, `JCW_9384`, `1B9A4476`, `1B9A4463`, `JCW_4140`, `JCW_9392`, `IMG_6269`, `IMG_6254`.

**Not recommended:**
- `JCW_3036`: awkward open mouth
- `JCW_3017`: the back of a head only

All photos will be resized for the web (sources are 4–25 MB each).

---

## 3. Shot list for the photographer

**Framing rule for page headers:** the site crops header photos to roughly **4:1 on desktop** (very wide and short). Shoot **landscape**, keep faces near the **vertical middle**, and leave some breathing room left and right. The homepage hero is closer to 16:9, with text over the bottom third.

**Season:** a few non-holiday shots of each, so the site doesn't read "Christmas" in July.

### Priority 1: fills a page that has no real photo option today

1. **Youth group on a Wednesday night.** Teens playing a game, laughing, in a discussion circle. Wide/landscape. This is the replacement for the VBS interim.
2. **Small-group Bible study around a table.** Women's or men's study, open Bibles and coffee, people talking to each other (not posed). For the Bible Studies header. Bonus: the men's breakfast at Frontier Café, which is very hometown.
3. **A tall (portrait) Sunday worship shot for the homepage on phones.** Phones show a tall, narrow slice of the hero. Shoot vertically from the center aisle or balcony with the cross and stage in the upper half and the congregation in the lower half, where the title text sits. Avoid long exposures so the chandeliers don't streak or flare, and keep holiday decor out of frame.
4. **Serving the community.** A meal, a work day, helping a neighbor, anything local. For the "Love Others" / "Impact the World" cards.
5. **Missions.** Any Oaxaca work-team photo, or a visiting missionary with the congregation. For the Missions header and the Impact the World card.
6. **Greeter at the front door.** Someone welcoming a family as they arrive, with the building visible. The ideal Visit header.

### Priority 2: upgrades to slots that have a decent interim

7. **Pastors/elders together**, casual, outdoors or in the foyer. Pastors header.
8. **Kids' Sunday School in action.** A teacher with kids, a craft, a lesson. For the Visit page "Children" section.
9. **Nursery welcome.** A volunteer receiving a child from a parent at check-in. Reassures young families.
10. **Coffee / foyer fellowship, non-holiday.** Wide, several conversations. Alternate for Love Others.
11. **Exterior in summer**, green grass, people walking in on a Sunday morning.

### Priority 3: nice to have

12. Baptism (if/when one happens).
13. Church events: picnic, potluck, VBS (more wide shots).
14. Worship from the side or stage, faces visible (most current worship shots are from behind).
15. Hands-on details: a Bible open on a lap, a coffee cup, a child's drawing. Useful as card backgrounds.

**Please deliver without watermarks**, full resolution.

---

## 4. Refresh plan (branch `aspirational-refresh`)

Done in two passes so each can be reviewed in the browser before merge.

### Pass 1: highest-impact pages

- **Homepage hero:** swap the photo. Keep the H1 and tagline. Add one small line: "Sundays at 10 AM · Stevensville, Montana."
- **Welcome paragraph:** end with "There's a seat saved for you."
- **Love God:** add one opening line: "Here you'll find a place to know God more deeply — and to serve Him with the gifts He's given you." The existing text follows unchanged.
- **Love Others:** open with "Stevensville is our home, and these are our neighbors." Trim the repeated "community." Link "Contact the church office" to the contact page.
- **Impact the World:** add one sentence linking to the Missions page, mentioning that some of our missionaries grew up right here in the Bitterroot.
- **Visit:** swap the photo. Warm the intro: "Whether it's your first Sunday or your first time in church…". Optional new Q&A: "What should I wear? Come as you are" (please confirm).
- **Youth:** swap in the VBS teen helpers photo. Add one parent line: "Parents, we'd love to meet you too." Add the TeamReach code LRYOUTH26 (confirm with Lucas first).
- Add an `objectPosition` option to `ImageHeader` so portrait photos can be framed.

### Pass 2: supporting pages

- **Pastors:** swap the photo. Change the intro to "Our pastors are your neighbors — a family doctor, a barber, a rancher… We'd love to get to know you." All facts come from the bios.
- **Contact:** swap the photo. Change the line to "Have a question, a prayer request, or just want to say hello?"
- **Missions:** add a one-sentence intro: "These are the people and ministries our church family prays for, gives to, and serves alongside."
- **Beliefs:** add a closing line: "Questions about what we believe? We'd genuinely love to talk."
- **404:** change to "We couldn't find that page — but you're still welcome here." Add a Plan a Visit button.
- **Default meta description:** change "Purposing to…" to "A church family serving Lone Rock, Stevensville and the Bitterroot Valley…" Keep the three keys.
- **New OG image** built from a real photo.

### Second photo batch (2026-12-29)

- **Visit header:** `1B9A4480-2` (building, golden light). Added `1B9A4647` (greeter at the door) and `1B9A4690` (nursery helper) in the page body.
- **Contact header:** `1B9A4772` (building in snow). Swap out in spring.
- **Pastors header:** `JCW_4148` (men serving communion). Tried `1B9A4669` (congregation, faces visible), not used.
- **Tried, not used:** `1B9A4731` (unflattering expression), the river baptism photos (too tight at 4:1), `1B9A4414` (watermark), `1B9A4686` (child's name tag is readable).
- **Still needed:** pastors/elders together, casual and smiling, framed wide; youth group night, adult small group around a table, portrait worship shot for the phone hero.
- **Consent:** confirmed for the children in `1B9A4690`.

### Later, as new photos arrive

- Replace the interim picks (Impact the World, Youth, Visit) with the Priority 1 shots.
- Replace the Bible Studies, Missions and Constitution headers.
- Optionally add a small caption prop to the cards (e.g. "VBS 2026"). Captions on real photos are a strong authenticity signal.

---

## 5. Open questions

1. Can we say "Come as you are" / give the service length (~90 min)?
2. Is the TeamReach code LRYOUTH26 OK to publish?
3. Bible Studies Sunday school blurb: is there coffee before service? (Only if true.)
