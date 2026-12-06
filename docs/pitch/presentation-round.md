# State/UT presentation round (NIT Srinagar, HSC 2027)

Format (HSC email, received 2026-11-28; replaces the 2026-11-23 "5 + 5 min" note): online PPT presentation and
jury interaction, **8-10 min talk + 5-8 min Q&A**, in the format already shared (HSC submission template).
Slot: **Sat 28 Nov 2026, 10:30 IST, Google Meet** (link and phone dial-in are in the email; kept out of this public repo).

Deck: `JK_kavach_Deck.pdf` / `.pptx` already follows the prescribed template slide for slide
(Cover, Problem – Proposed Solution, Technical Approach, Impact Potential, Feasibility and Risk Analysis, Team,
References; 7 slides; instruction slide removed; team-name oval, logo and footer kept). No rebuild needed:
the longer slot is filled by saying more per slide, not by adding slides.

## 9-minute talk track (rehearse with a timer)

Target split: 30 s / 150 s / 120 s / 90 s / 90 s / 40 s / 20 s = 540 s (9:00). The clock marks show where you
should be. Lines in [brackets] are optional: cut them if you are behind the clock mark, so you land between 8:00
and 9:30 and never pass 10:00.

**1. Cover (0:00 – 0:30)**
Good morning, respected members of the jury. I am Ritik Bhardwaj, team kavach, ID HSC|JK|00032, a solo entry from
NIT Srinagar under Theme 11, Disaster Mitigation and Resilience. My project is YatraKavach, "kavach" meaning shield:
landslide and crowd risk early warning for the Vaishno Devi yatra route. If you remember one line from today, let it
be this: the warning existed; the decision did not.

**2. Problem – Proposed Solution (0:30 – 3:00)**
*Problem (about 70 s).* Three disasters on J&K pilgrim routes. Amarnath, 8 July 2022: a flash flood, with no rain
data from the upper reaches. Chasoti on the Machail yatra, 14 August 2025: IMD alerts were out for the region, the
yatra went on, and about 61 to 64 people died. Adhkuwari on the Vaishno Devi old track, 26 August 2025: a landslide
at 14:40, at least 34 dead. [The shrine board says it closed the old track by 12:00.]
India does not lack systems. IMD forecasts rain, GSI issues landslide bulletins, the shrine board has RFID cards and
CCTV, and NDMA's SACHET can send mass alerts. But they work in silos and at district scale. A district warning does
not say which 500 metres of a 13-kilometre trek to close, how many people stand on it right now, or who must decide.
That step, from "regional alert" to "close this stretch, move these people, now", with a record of who decided, is
what was missing all three times.

*Solution (about 80 s).* YatraKavach is that step. It does five things.
One: it cuts the three Vaishno Devi tracks, the trunk from Katra to Adhkuwari, the old track and the Himkoti track,
into 35 segments of about 500 m, with slope from a digital elevation model.
Two: every hour it scores landslide hazard per segment from rain over 3 hours, 24 hours and 15 days, against
published Himalayan thresholds, and raises the level on steep slopes and where slides happened before. Every level
comes with its reason in numbers.
Three: it adds people: how many pilgrims are on that segment now. Hazard together with exposure is the risk.
Four: it proposes one action per track, for example "hold pilgrims at Adhkuwari" or "clear these segments". Nothing
goes out automatically: a named officer approves, and RED needs two different officers.
Five: the approved alert goes out as CAP 1.2, the Common Alerting Protocol that SACHET already uses, in English,
Hindi and Urdu, and every step goes into a tamper-evident log.
What is new is not a better forecast. It is hazard times the people exposed right now, the queue a hold will create,
and a decision that is owned and recorded.

**3. Technical Approach (3:00 – 5:00)**
This is a working prototype, not a mock-up. The backend is Python and FastAPI on PostgreSQL with PostGIS, which
stores each segment as a line on the map. The officer console is a web map built with MapLibre. It has 258
automated tests, and they pass.
It runs only on open data: OpenStreetMap for the tracks, Copernicus elevation for slope, and hourly rain from
Open-Meteo in three weather models, GFS, ECMWF and ERA5, so the officer sees the spread instead of one number.
The rules are simple on purpose, so an officer can check them. YELLOW starts at 14.35 mm of rain in a day, from a
2024 study on the NH-44 Udhampur–Banihal highway. RED is 144 mm in 24 hours, or a rain intensity–duration curve,
both from Nepal Himalaya research. [All thresholds sit in one versioned config file, and every score stores the rule
version it used.]
For crowds, an AI model, DM-Count, estimates how many people are in a camera frame and turns that into persons per
square metre. [In the demo it runs on a normal CPU, on openly licensed festival photos, not shrine cameras, and the
console says so.]
The approval flow escalates after 10 minutes with no answer, and a senior officer can "break glass" with a written
reason. The log is hash-chained and the database blocks any edit or delete.
This screenshot is the replay of 26 August 2025 at 5 a.m.: the old track is already RED, and the panel shows the
rain numbers that caused it. The code is public on GitHub, and the demo video was submitted with the entry.
On AI use: I used Claude Code as a coding and research agent. About 60 to 65 percent of the code and documents are
AI-generated under my direction. I chose the problem, set the requirements, approved every design and checked the
results.

**4. Impact Potential (5:00 – 6:30)**
Vaishno Devi alone allows up to 50,000 pilgrims a day, so one wrong hour on one segment can mean hundreds of people.
I replayed the real rain of August 2025, hour by hour. With the GFS model, the Adhkuwari segment turned RED at 5 a.m.,
9.5 hours before the slide. With ECMWF and ERA5 the lead was about 1.5 hours. I show the weak case on purpose: an
officer must see how much the models disagree.
Then I asked what that warning means for people. In a simulated crowd, if the hold had been approved at the first
ORANGE warning, zero pilgrims would have been on the slide segment at 14:00, in all three models. With no action,
674. That crowd is simulated, and it is labelled SIMULATED everywhere.
The users are the shrine-board control room, J&K SDMA, SDRF and police. The people protected are pilgrims, pony and
palki operators, and shopkeepers on the track. [It serves SDG 11.5, fewer deaths from disasters.]
And it scales: for Amarnath, Machail, Char Dham or Sabarimala, only the segments and thresholds change. [A new
language such as Dogri, Kashmiri or Pahari is one more message template, checked by native speakers.]

**5. Feasibility and Risk Analysis (6:30 – 8:00)**
Is it feasible? It already runs end to end, on open data and one small server, it is open source under MIT, and its
output plugs into SACHET without a new format.
Now the risks, honestly.
First, the thresholds come from NH-44 and Nepal studies; they are not calibrated for these tracks. So I do not
propose to switch it on. I propose three phases. Phase one: a read-only pilot for one monsoon on the old track and
Himkoti, with the shrine-board control room and SDRF; no public alerts, only a comparison of its proposals with the
real decisions. Phase two: calibrate with local slide records, IMD radar and three to five rain gauges on the track.
Phase three: connect real RFID gate counts and CCTV, and send approved alerts to SACHET and the public-address system.
Second, alert fatigue: a system that shouts all monsoon gets ignored. It groups alerts per track and level; in the
replay, 27 open alerts became 6.
Third, a hold moves the risk: stopping the ascent packs the Katra gate to 5.4 people per square metre. So the
officer sees that queue before approving.
[Fourth, the crowd counts are simulated today; the real input is the shrine board's RFID data, which needs a
data-sharing MoU.]

**6. Team (8:00 – 8:40)**
I am a solo team, third-year B.Tech IT at NIT Srinagar. I framed the problem, made the design decisions, directed the
AI agent and validated the replay. Two lessons changed the project. Machail is incomplete in OpenStreetMap, so I
narrowed the scope to Vaishno Devi and did one route properly. And my first replay used the very slide it was
predicting as an input, a data leak. I fixed it by dating every past-slide factor, so the replay knows only what was
known at that hour.

**7. References + close (8:40 – 9:00)**
All sources are on the last slide, and every simulated number is labelled SIMULATED. To close: the forecast is not
the gap; the decision is. YatraKavach makes that decision fast, owned and recorded. Thank you. I am happy to take
questions, [and I can show the live console if you wish].

## Q&A prep (5-8 min: answer in 2-3 sentences, then stop)

| Likely question | Short answer |
|---|---|
| GSI and IMD already issue warnings. Why this? | GSI bulletins are district-scale (no J&K district on the 2025 list) and IMD alerts cover regions. A 13 km trek needs per-segment action and a named decision-maker; that step is what failed in 2025. |
| Your lead time is only 1.5 h with two models. Is that useful? | It is enough to stop the ascent and clear a 500 m stretch, and with GFS it was 9.5 h. I show the spread to officers instead of one number; IMD radar input is the first upgrade. |
| Thresholds are not calibrated. Can you trust them? | Not yet, and I say so. That is why the pilot is read-only for one monsoon: compare proposals with real decisions and local slide records, then calibrate. |
| Why thresholds and not a machine-learning hazard model? | There are not enough labelled local slide records to train one without overfitting. Published thresholds are explainable and auditable, which an officer needs; ML is a candidate once the pilot collects data. |
| The crowd data is simulated. What is real? | Rain, terrain, tracks, scoring, approval flow, CAP output and audit log are real. Pilgrim counts stand in for the shrine board's RFID data, which needs a data-sharing MoU. |
| How did you get 674 and 0? | The replay re-runs the SIMULATED crowd with the ascent stopped at each warning time and counts who is still on the slide segment at 14:00 (`GET /api/impact/counterfactual`). It shows the cost of waiting, not a real head count. |
| Won't it raise false alarms all monsoon? | Alerts are grouped: one per track and level (27 down to 6 in the replay). An officer approves every action, so nothing goes public automatically. |
| What if the officer ignores it or delays? | Escalation after 10 minutes, two officers for RED, break-glass with a written reason, and every step is in a hash-chained log. Accountability is the point. |
| What about privacy of RFID and CCTV data? | It uses counts, not identities: gate counts per segment and a density number per camera frame. The crowd model counts people; it does not recognise faces. |
| What if the server or the internet fails? | Not built yet, and the read-only pilot keeps the current process as the fallback. For production: a standby server, and the alert itself travels on SACHET's own channels. |
| Mobile coverage is weak on the track. | The action is a hold at a gate or holding point, done by shrine-board staff and police, so it does not need the pilgrim's phone. Phase 3 of the roadmap sends approved CAP to the public-address system as well as SACHET (planned, not built). |
| How good is the rain data? | It is a 9-25 km model grid, so it can miss a local cloudburst. That is why the plan adds IMD radar and 3-5 rain gauges on the track. |
| How much did you build vs the AI? | About 60-65% of code and documents are AI-generated under my direction. I chose the problem, set every requirement, approved each design and fix, and validated the replay numbers myself. |
| Cost to deploy? | One small server and open data; open source (MIT). The real costs are a few rain gauges and staff time for the pilot. |
| Why Vaishno Devi first, not Amarnath or Machail? | It has the best data (RFID, CCTV, a fixed track) and the 2025 slide to validate against. Machail is incomplete in OpenStreetMap; it is the next site. |
| How does the AI crowd count work and how good is it? | DM-Count estimates a density map from a camera frame; error is about 60 people per image on the ShanghaiTech A benchmark. It must be checked on shrine-board CCTV. |
| Who would own and run it? | The shrine-board control room with J&K SDMA; SDRF and police act on the proposals. |
| Have you talked to SDRF, SDMA or the shrine board? | Answer truthfully. If not yet: "Not yet; that is the first thing I want from this round: a contact for the read-only pilot." |
| What do you need from the next round / mentor? | A contact at SMVDSB or SDMA for the pilot, local landslide records, and feedback on the officer workflow. |

## Before the slot (10:30 IST)
- [ ] Rehearse the talk with a timer twice; check the clock marks; stop by 9:30.
- [ ] Join the Meet by 10:15. Test screen sharing once: share the window with the PDF in full screen, not the whole desktop.
- [ ] Keep the phone dial-in number from the email ready in case the laptop audio fails.
- [ ] Keep the GitHub page and the demo video open in tabs in case the jury asks to see it.
- [ ] Optional live console: start it before 10:00 (`docker compose up -d --build`, load segments and replay rain,
      `POST /api/replay/run?until=2025-08-26T14:00:00%2B05:30`, about 30-60 s), open http://localhost:8000/ in REPLAY.
      If it does not come up, show the video instead; do not debug live.
- [ ] Mentor details sent to the nodal officer (draft kept outside the repo).
