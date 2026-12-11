# Portfolio v5: v2, trimmed

Same file, same look, same intro gate and routing as portfolio-v2. Changes:

- **Projects: 3, unchanged.** SPUR, Reverie and Social media.
- **Services: 3 → 2.** 01 Clinic & med spa marketing (the EliteMD page is folded in). 02 Video editing & event coverage (editing and events merged).
- **Removed duplicates:** the EliteMD page, the Contact page, and repeated service lists and stats. Old links (#/elitemd, #/contact, #/services/events and others) redirect.
- **Numbers updated:** 2M Las Vegas reel, 3M on TikTok, 30K+ fashion recaps.
- **Get in touch is now Book a call:** your Calendly calendar opens right on the page. No form.

## Booking

The Book a call page (#/apply) shows your Calendly (calendly.com/akshens/30min, 30 min, Google Meet) right on the page. Every "Book a call" button on the site leads there. To use a different event, search index.html for `booking:` and swap the link.

## Phone alerts

Install the Calendly app (iOS / Android), sign in, and allow notifications. Each booking pings your phone and lands in Google Calendar with the Meet link.

## Publish

This folder has no CNAME file, so it won't take over akshen.info. Push it as its own repo, or copy index.html over portfolio-v2's when you're ready to swap.

## On phones

Under 700px wide, the site shortens itself: photo rows and profile previews swipe sideways (with a "1 / 5 · Swipe" counter), longer copy folds behind "Read more", SPUR's scenes change with a sideways swipe, and the duplicate scene list, the press preview and the Services intro photo are hidden. Desktop is unchanged. All of it sits in the blocks marked MOBILE LAYER in index.html.
