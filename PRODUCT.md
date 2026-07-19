# Crate Companion

An adaptive audiovisual companion for dogs who spend time home alone. It watches for signs of distress and responds with escalating calming content, learning what actually works for your dog. Built first for Mika.

## The value proposition

Most pet tech points a camera at the dog so the owner feels better. This points a screen and speaker at the dog so the dog feels better, and only involves the owner when the dog genuinely needs them.

> The product is not the screen. It is the loop: detect, respond, escalate, learn.

For the dog: a home-alone experience that responds to how they are actually doing. Silence when calm (dogs sleep 12+ hours a day, blasting content at a sleeping dog is noise pollution). Calming music at the first signs of restlessness. Nature video if that fails. The owner's voice if that fails. The intervention matches the moment.

For the owner: fewer guilty exits and fewer surprise disasters. You get a push notification only when all three tiers have failed, which means every alert is real. And you get data: a timestamped log of every bark, escalation, and calm-down, so "is she getting better?" has an answer instead of a feeling.

What this is not: a treatment for clinical separation anxiety. That needs a behaviorist and often medication. This is enrichment and early intervention for the much larger population of dogs who are bored or mildly distressed, and a monitoring layer that tells you which one you have.

## How it works

1. Owner leaves. Device rests dark and silent, listening
2. Mic detects barking or whining against an adaptive background baseline
3. Tier 1: calm music plays, screen wakes
4. Four or more barks in 90 seconds escalates to tier 2 (nature video), then tier 3 (owner's recorded voice)
5. If all tiers fail, owner gets a push notification and can check the live camera and talk through it
6. Ten quiet minutes de-escalates back to resting
7. Everything logs to an exportable CSV

## Prototype specs (v1, as built)

Hardware, all off the shelf, $254:

- Samsung Galaxy Tab A11 8.7 inch, 90Hz display, wifi, 64GB ($128)
- Kid-proof EVA foam case, no hard edges ($17)
- 198 degree clip-on fisheye lens over the front camera ($14)
- Crate-bar mount, headrest style or ball-joint clamp ($17 to $30)
- Anker 20W UL-listed charger with 10 foot braided cable in a bite-resistant sleeve ($22)
- TP-Link Tapo C100 camera for owner live view, two-way talk, and continuous local recording ($16)

Mounted outside the crate, screen facing in. No battery, cord, or hard edge within reach of teeth.

Software:

- Custom single-file web app running in Fully Kiosk Browser (Android)
- Bark detection: Web Audio API, adaptive RMS baseline with spike detection, three sensitivity levels
- Content: YouTube embeds, owner-configurable per tier
- Schedule: active-hours window (hard shut-off timer), auto de-escalation, screen rest when calm
- Notifications: ntfy push to iPhone
- Logging: local event log with CSV export, nothing leaves the device
- Owner controls: hidden settings panel (five taps), Tapo app for live view and talk

## The validation gate

Two to four weeks of real absences with Mika, scored from the Tapo footage. The question: does adaptive content measurably reduce barking, pacing, and bedding-nibbling versus a silent baseline, and does the effect survive past the novelty window (roughly session three onward)?

If yes, the path is a 20 to 50 dog beta on the same hardware, then an ODM-built dedicated unit at roughly $105 to $130 COGS, $249 retail, with a $6 to $10 per month subscription for the content library and behavior reports. The defensible asset is the outcome data: which interventions work for which dogs. Nobody has that dataset. The hardware anyone can copy.
