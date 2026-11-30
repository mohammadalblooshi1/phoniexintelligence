# PHONIEX Research Log

Daily research notes for PHONIEX Intelligence (phoniexintelligence.com) and its assistant مساعد العنقاء (PHONIEX AI).
Each day adds one dated section covering UAE websites (look, feel, tone, Arabic handling) and booking or AI-assistant products (features, flows, user complaints).
Rules: research only; never repeat a site already listed; paraphrase, never copy; only keep ideas that fit PHONIEX (Emirati Arabic first, human-first, honest AI, max 3 alerts, no flags or falcons, no mobile app).

---

## 2026-11-30 (UAE time; the run fired just before the 1–13 Dec period)

Note: several home pages (TAMM, u.ae, DEWA, RTA, Louvre Abu Dhabi, Dubai Culture, Fresha, Okadoc, Eat App, Justlife, Cal.com, Smith.ai) could not be fetched directly, so their own subpages, help pages or App Store listings were used instead. Text-only fetching meant colours and typography were rarely visible.

### Sites checked today (29)

UAE sites (look, feel, tone):
1. DEWA Rammas — https://dewa.gov.ae/en/about-us/dewa-digital-journey/rammas — Dark teal theme. Arabic/English AI chat across web, WhatsApp and Alexa, with bill payment inside the chat. The chat pop-up uses a second name, which is confusing. No path to a person is shown.
2. RTA Mahboub (driving-test booking) — https://www.rta.ae — Book, reschedule and pay for a driving test inside WhatsApp, using a phone number that is already verified, so there is no login.
3. TAMM 3.0 (from a news article) — https://www.mediaoffice.abudhabi — AI assistant covering more than 800 services, with Arabic and English voice. A live human agent is offered separately (TAMM Care), not inside the chat.
4. Louvre Abu Dhabi tickets — https://www.louvreabudhabi.ae/en/buy-ticket/admission — Clear 4-step numbered flow. UAE-specific ticket categories (teachers, military, resident seniors). No chatbot.
5. Dubai Culture, Al Fahidi — https://dubaiculture.gov.ae/en/attractions/heritage-sites/al-fahidi-historical-neighbourhood/ — Pattern dividers between sections. Identity comes from architecture (wind towers, gypsum, teak, high windows). English only was seen.
6. SMCCU cultural meals — https://cultures.ae/program/cultural-meals — Book an Emirati-hosted breakfast, lunch or *fuala* (tea time). Booking cards for date, time and party size, a People of Determination flag, and a WhatsApp alternative.
7. Al Fanar, Expo City — https://expocitydubai.com/en/eat-and-drink/alfanar/ — Styled on 1960s Dubai and framed as a "mini-museum" of food heritage. No booking on the page.
8. Arabian Tea House (Visit Dubai) — https://visitdubai.com/cs/places-to-visit/arabian-tea-house — Calm courtyard and tea-led mood. No booking.
9. Expo City, Plan Your Visit — https://expocitydubai.com/en/plan-your-visit — "Cultural respect" etiquette section and Arabic place names. The Arabic toggle uses a flag icon (avoid this). Publishes an `llms-full.txt` file for AI models.
10. Jumeirah, Madinat Jumeirah — https://www.jumeirah.com/en/stay/dubai/madinat-jumeirah — Luxury "Arabian nights" copy, a resident rate, and contact by phone or email only.
11. Al Seef Heritage Hotel (Hilton) — https://www.hilton.com — Generic chain template with an unfilled placeholder in its meta text. Heritage appears only in the hotel's name.
12. Bateel — https://bateel.com/ar/our-story — Identity comes from the date palm and gift presentation. The /ar/ page served English.
13. Mediclinic app FAQ — https://www.mediclinic.ae/en/corporate/Mediclinic-app/mediclinic-app-faq.html — In-person, video or phone booking in Arabic and English. Opt-in alert when an earlier slot opens.
14. Sharjah Archaeology Authority — https://saa.shj.ae/en/about/ — Formal, deferential tone. No language switch was seen.

Booking and AI products:
15. Fresha — https://www.fresha.com/blog/how-to-protect-your-business-against-no-shows-and-late-cancellations — The cancellation policy is shown when booking. At most 2 reminders. Deposits.
16. Okadoc — https://apps.apple.com/ae/app/okadoc/id1376482341 — UAE clinic booking with video visits. Arabic/RTL was added later. Rated 3.4, with display bugs reported.
17. Vezeeta — https://apps.apple.com/eg/app/vezeeta/id1010281314 — Arabic and English, instant confirmation, home visits.
18. Eat App — https://restaurant.eatapp.co/-whatsappcampaigns — Two-way WhatsApp confirmations and abandoned-booking follow-up. Arabic not mentioned.
19. SevenRooms Voice AI — https://sevenrooms.com/platform/VoiceAI/ — Recognises returning guests and sends upset callers to a named staff number in real time.
20. Slang.ai (review) — https://www.perfectvenue.com/post/slang-ai-review — Offers a sister branch when full. VIPs bypass the AI and go straight to staff.
21. Justlife — https://apps.apple.com/ae/app/justlife-home-services/id1107705982 — Rebook your favourite worker. Reviews complain about being passed around and missed callbacks.
22. Platinumlist — https://platinumlist.net/for-organisers/uae-ticketing/ — AI event search (beta) and fan resale. Arabic not mentioned.
23. Wego — https://blog.wego.com/wego-support-features-for-trip-changes-emergencies/ — AI chat plus 24/7 human help in Arabic and English on WhatsApp, including emergency cases.
24. Cal.com Cal.ai — https://cal.com/ai — Outbound AI calls to confirm, remind or rebook after a no-show. The transcript is saved on the booking.
25. Calendly Notetaker — https://calendly.com/notetaker — Warns attendees before recording. Recaps are private and can be passcode-protected.
26. Granola — https://www.granola.ai/blog/why-granola-doesnt-use-a-bot — No bot joins the meeting, audio is discarded after transcription, and the user is reminded to ask for consent.
27. Reclaim.ai — https://reclaim.ai/buffer-time — Automatic buffer time and travel time around meetings.
28. Smith.ai bilingual — https://smith.ai/features/bilingual-answering-service — AI answers first, then hands to a human with the full context. Switches language mid-call.
29. Booksy (complaints) — https://www.trustpilot.com/review/booksy.com?page=1 — Disputed deposits and fees, and more spam after signing up.

### Unique ideas worth keeping

1. **Book by occasion, not just by clock time.** From https://cultures.ae/program/cultural-meals.
   - Why unique: no booking tool seen lets you pick *fuala*, *ghada* or a majlis visit as the type of slot.
   - PHONIEX version: the assistant offers Emirati occasion-based choices ("فوالة العصر", "زيارة مجلس", "غدا") that map to real times, with the clock time shown second.
2. **Handover card, so nobody repeats themselves.** From https://smith.ai/features/bilingual-answering-service and https://sevenrooms.com/platform/VoiceAI/.
   - Why unique: UAE gov bots (Rammas, TAMM, Mahboub) show no step to a person inside the chat.
   - PHONIEX version: on a complaint or emergency, the assistant writes a short Arabic summary card. The person and the staff member both see it, and the user can tap "كلم شخص" at any time.
3. **"An earlier slot opened" as one of the 3 alerts.** From the Mediclinic FAQ and Fresha's 2-reminder cap.
   - Why unique: it turns a reminder into something useful rather than a nag.
   - PHONIEX version: an opt-in alert that counts toward the 3-alert limit. It is sent once, and the user can take the slot with one reply.
4. **Minutes with consent first and no audio kept.** From https://www.granola.ai/blog/why-granola-doesnt-use-a-bot and https://calendly.com/notetaker.
   - Why unique: after the Otter recording lawsuit, consent is a trust advantage.
   - PHONIEX version: before recording, the assistant announces itself in Arabic and asks consent. Audio is deleted after transcription, and the minutes are private by default.
5. **Arabic-first public file for AI models (llms.txt).** From https://www.expocitydubai.com/llms-full.txt.
   - Why unique: no other UAE site seen does this.
   - PHONIEX version: publish `llms.txt` in Emirati Arabic and English, stating plainly what مساعد العنقاء can and cannot do. It doubles as an honesty statement.
6. **Heritage-house visual language.** From the Dubai Culture Al Fahidi page and Al Fanar.
   - Why unique: it goes beyond dune stock photos and avoids flags and falcons.
   - PHONIEX version: high narrow-window frames for images, gypsum-white and teak tones, and Sadu-pattern dividers between sections.

### Gaps seen in others

- Arabic comes second everywhere: URLs default to /en, several /ar pages serve English, and none support Emirati dialect.
- AI chats rarely offer a visible human handoff, and complaints get bounced around (Justlife, Vezeeta, Calendly reviews).
- AI honesty is uneven: inconsistent bot names, and no site says what its bot cannot do.
- Bookings stop at confirmation: no user-controlled reminder limits, and spam after sign-up is a known complaint (Booksy).
- Recording without clear consent is a live trust problem (the Otter lawsuit).
- Language toggles use flag icons, and the identity cues are "Arabian nights" clichés or missing entirely.
