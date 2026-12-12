# cheaper than elevenlabs: what a finished minute really costs, what you give up when you switch, and when staying put is the right call

Fish Audio's Plus plan costs **$11 a month on annual billing** for about 200 minutes of speech, which works out to roughly **$3.30 an hour**. ElevenLabs' subscription tiers land between **$9.90 and $12 an hour** for the same kind of output, and its $6 Starter plan covers about 30 minutes at about $0.20 a minute. At a realistic volume the gap is wider than those headline numbers suggest: 200 finished minutes a month costs $40 on ElevenLabs Starter and $11 on Fish.

Below is the arithmetic behind both figures, including the retakes that push real projects past the sticker rate, the licence limits that only appear in the FAQ, and the cost almost nobody quotes, which is that your cloned voice does not move with you.

> **Most readers should start on Fish Audio Plus**: 250,000 credits, about 200 minutes, one professional clone and a commercial licence, $11 a month billed yearly ($132) or $15 month to month. Stay on ElevenLabs Starter if you publish under about 55 finished minutes a month and mostly want its stock English voices. Building a real-time voice agent? Price Cartesia's $5 Pro tier first. 👉 [See Fish Audio's current plans and prices](https://fish.audio/plan?fpr=updths)

## What each Fish Audio plan actually buys

Fish bills in credits, and its own documentation sets the conversion at about **1,250 credits per minute** of English speech, with one credit charged per UTF-8 byte of text. That is why a 250,000-credit plan lands at 200 minutes rather than the 250 you might expect from a characters-based competitor.

| Plan | Price | Audio per month | What else changes | Buy |
| --- | --- | --- | --- | --- |
| Free | $0 | 8,000 credits (up to 7 minutes) | 500-character generations, 3 public voice slots, standard speed | [Free tier](https://fish.audio/plan?fpr=updths) |
| Plus | $15/mo, or **$11/mo billed yearly** ($132/yr) | 250,000 credits (about 200 minutes) | 15,000-character runs, Voice Design, 10 private voice slots, 1 professional clone, commercial use | [Plus plan](https://fish.audio/plan?fpr=updths) |
| Pro | $100/mo, or **$75/mo billed yearly** ($900/yr) | 2,000,000 credits (about 1,620 minutes) | 3 team seats, 30,000-character runs, 5 professional clones, unlimited voice slots, 7-day money-back guarantee listed on the plan | [Pro plan](https://fish.audio/plan?fpr=updths) |
| Max | $999/mo, or **$749/mo billed yearly** ($8,988/yr) | 25,000,000 credits (about 20,000 minutes) | Highest-volume tier for teams; seat and voice-slot terms are listed on the plan page | [Max plan](https://fish.audio/plan?fpr=updths) |

Three details worth knowing before you pick a column. Yearly billing saves at least 25% and you can switch between monthly and yearly at your next billing cycle. Unused minutes **do not roll over**, so a slow month is money gone. And the free tier's feature list includes a commercial-use line, but Fish's own FAQ describes free generations as personal use, so do not put the $0 plan behind a monetised video.

## How much cheaper is it, per finished minute?

Every vendor counts differently. ElevenLabs counts credits at roughly 1,000 per minute. Cartesia counts 750 to 800 credits a minute. Speechify counts one credit per second. Fish counts bytes. OpenAI counts tokens. Comparing any two of them at the sticker price is close to meaningless until you convert to one finished minute of audio.

The table below uses 1,000 characters per finished minute for the character-billed engines, and Fish's own published 1,250 bytes per minute for Fish. The last column adds a **1.3× retake factor**, which assumes you generate three takes to keep one. Keep one in two instead and every number roughly doubles, except Kokoro.

| Engine and plan | Sticker price | Per finished minute | Per hour after 1.3× retakes |
| --- | --- | --- | --- |
| ElevenLabs Starter ($6/mo, 30 min) | $0.20/min overage | $0.20 | $15.60 |
| ElevenLabs Creator ($22/mo, 121 min) | $0.18/min | $0.18 | $14.05 |
| ElevenLabs v4 API | $80 / 1M characters | $0.08 | $6.24 |
| ElevenLabs Flash and v4 Turbo API | $40 / 1M characters | $0.04 | $3.12 |
| **Fish Audio Plus, yearly** | $11/mo, 200 min | **$0.055** | **$4.29** |
| Fish Audio Plus, monthly | $15/mo, 200 min | $0.075 | $5.85 |
| **Fish Audio API (s2.1-pro)** | $15 / 1M UTF-8 bytes | **$0.019** | **$1.46** |
| Cartesia Pro ($5/mo, ~133 min) | $0.038/min | $0.038 | $2.96 |
| Google Chirp 3: HD | $30 / 1M characters, 1M free monthly | $0.03 | $2.34 |
| Amazon Polly Generative | $30 / 1M characters, 100K free monthly for 12 months | $0.03 | $2.34 |
| OpenAI tts-1 | $15 / 1M characters | $0.015 | $1.17 |
| Kokoro-82M, self-hosted | $0 licence, your hardware | electricity | electricity |

Two things this table makes clear. The subscription numbers and the API numbers are different markets: Fish's API comes in near $1.46 an hour even after retakes, while its Plus plan is $4.29, because you are paying for the browser studio and the professional clone slot rather than raw characters. And the free monthly allowances at Google and Polly are real, if you can live with their voice catalogues and, in Polly's case, a free tier that expires after twelve months.

Run the volume you actually publish. At 200 finished minutes a month, ElevenLabs Starter costs $6 plus 170 extra minutes at about $0.20, so **$40**. Fish Plus costs **$11** on annual billing, or $15 monthly. Over a year that is $132 against $480, a saving of about $348.

At 60 minutes a month the picture flips toward indifference. ElevenLabs Starter is $6 plus 30 extra minutes at $0.20, so $12. Fish Plus annual is $11. The crossover sits near **55 finished minutes a month** on annual billing, or about 75 minutes if you pay Fish monthly. One comparison site puts the practical rule of thumb at "don't switch below 30 minutes, do switch past about two hours", which brackets the same zone from either side.

There is a second-order effect worth noting. On a metered plan, retakes cost money directly. On a fixed allowance like Plus, retakes cost you output instead, unless you blow through the cap. That matters if your scripts need many passes.

👉 [Start with Plus at $11 a month on yearly billing](https://fish.audio/plan?fpr=updths)

## What you give up when you leave ElevenLabs

Voice quality, mostly. ElevenLabs' v4 and v4 Turbo models have held the top of the Artificial Analysis speech leaderboard since they launched on 28 September 2026, and the company cut API rates by around 20% around the same release. One 2026 comparison describes Fish Audio as the closest match on emotion and pacing and the best pick specifically for narration, at roughly a third of the hourly cost. "Closest" is doing real work in that sentence. If the voice itself is the product, audition Fish on your own script before you move a whole series over.

Three other things change.

**Clones do not migrate.** A voice you cloned at ElevenLabs stays at ElevenLabs. Moving means going back to the original recordings and running the new vendor's consent and verification process from scratch. Budget an afternoon, plus whatever time the speaker needs to re-approve.

**Language coverage differs.** ElevenLabs reads in more than 90 languages. Google covers 130+, Azure ships 30+ zh-CN neural voices. Fish handles Mandarin, and its byte-based billing means a Chinese character costs three bytes but carries more speech, so a minute costs roughly the same in either language by Fish's own account.

**Feature breadth.** No timeline editor on Fish. Murf and Speechify Studio both ship studio editors aimed at marketers and trainers. If you chose ElevenLabs for the editing surface rather than the voice, a cheaper engine will not replace it.

On cloning terms, Fish is generous where it counts: a professional clone slot is included on **every paid plan**, so Plus at $11 gets you one, and Pro gets you five. ElevenLabs gives instant cloning from Starter ($6) but professional cloning only from Creator ($22). Cartesia gives instant cloning from Pro ($5) and professional cloning only from Startup ($49).

👉 [Compare the Fish Audio tiers that include commercial rights and a clone slot](https://fish.audio/plan?fpr=updths)

## The costs that never appear in a per-minute price

**Free tiers rarely include commercial rights.** ElevenLabs' free plan excludes commercial use. Fish's free plan is personal use by its FAQ. Speechify Studio's free plan has no commercial rights and no MP3 export. Cartesia's licence starts at Pro. If a video has an affiliate link or an ad in front of it, you are on a paid plan, whichever vendor you pick.

**Annual billing is a lock-in with a discount attached.** Speechify Studio Starter is $100 a year and annual only. Murf's $19 Creator price is the annual rate. Fish's yearly Plus at $132 is a commitment, though you can switch billing cycles at renewal and the Pro plan page lists a 7-day money-back guarantee.

**Deprecations delete work.** OpenAI scheduled tts-1, tts-1-hd and both gpt-4o-mini-tts snapshots for shutdown on **6 January 2027**, so a build started today on those models has weeks to live. PlayHT is already gone: Meta acquired its parent in July 2025, the API went offline weeks later, and the remaining products closed on 31 December 2025 with clones and saved audio deleted. Cheap is only cheap if the endpoint still exists next year.

**Per-generation caps force chunking.** Fish's Plus allows 15,000 characters per pass, roughly 15 minutes of speech. Longer files need splitting, and Free caps you at 500 characters.

## Which engine fits which job

- **Narration where the voice carries the video, budget under $50 a month:** Fish Audio Plus. Expressive reads close to ElevenLabs at about a third of the hourly rate.
- **Narration where voice quality is the product:** stay on ElevenLabs v4 until a blind test on your own script says otherwise. Its API at $80 per 1M characters is roughly double Fish's per-hour cost after retakes, which may be a fair trade.
- **Real-time voice agents:** Cartesia. Sonic 3.6 is built for latency, Pro is $5 for about 133 minutes, and overage runs $65 per 1M credits.
- **Self-hosted with a commercial licence:** Kokoro-82M under Apache 2.0, or Chatterbox under MIT with 23 languages and cloning from about 10 seconds of audio. Both need a GPU. Hosted Kokoro runs under $1 per 1M characters.
- **Mandarin first:** MiniMax Speech 2.8 or Azure. MiniMax charges $100 per 1M characters for HD internationally and ¥3.5 per 10,000 characters in China, where one Chinese character counts as two. Azure Neural is $15 per 1M characters with 500,000 free monthly.
- **You need to pay with Alipay or WeChat Pay:** Fish says it accepts "various regional payment methods" through its processor, and Alipay support is not confirmed. Chinese vendors such as iFlytek accept both, with memberships from ¥45 a month. If the payment method is non-negotiable, buy where it works.

## Does a cheaper voice change what you can publish?

No, but the disclosure rules are worth thirty seconds, because they vary by platform and by what you do with the audio.

YouTube requires a label when realistic synthetic content makes a real person appear to have said or done something they did not. It explicitly lists cloning your own voice for narration or voiceover as a change that does **not** need disclosure. Repeated failure to disclose can get content removed or cost you access to the Partner Programme.

TikTok requires clear disclosure of realistic synthetic media, and bans synthetic likeness of private adults, young people and public figures for endorsements. A stock AI narrator over B-roll sits in a grey area on both platforms, and switching vendors does not change any of it.

## FAQ

**Is Fish Audio actually cheaper than ElevenLabs?**
Per finished minute, yes, by roughly three times on subscriptions. Fish Plus at $11 for 200 minutes is $0.055 a minute. ElevenLabs Starter is $0.20 a minute, and its plans average $9.90 to $12 an hour. On API pricing the gap narrows to about $1.46 versus $3.12 an hour after retakes, against ElevenLabs Flash and v4 Turbo.

**Can I use the free plan for client work?**
Not on Fish, ElevenLabs or Speechify. All three restrict free output to personal use, or withhold commercial rights entirely. Cartesia's licence begins at Pro.

**Can I move my cloned voice to a different vendor?**
No. Clones are tied to the platform that made them. You will need the original recording and a fresh consent and verification process, which is why switching costs more than the subscription difference in the first month.

**I publish about 30 minutes a month. Should I switch?**
No. At 30 minutes, ElevenLabs Starter costs $6 and covers you. Fish Plus costs $11 or $15 and buys capacity you are not using. Revisit it around 55 minutes, where the two meet on annual billing, and past 120 minutes the saving is over $20 a month.

**What happens to unused minutes?**
They expire. Fish resets credits at the start of each billing cycle and does not roll the remainder forward, so size the plan to your real output rather than your best month.

## The rule, by volume

Under about 55 finished minutes a month, ElevenLabs Starter is cheaper than Fish Plus and you keep the better voice. Between 55 and 200 minutes, Fish Plus on annual billing saves you $25 to $29 a month against ElevenLabs' overage rate. Past 200 minutes, either move to Fish Pro at $75 a month yearly, or keep Plus for the browser studio and push bulk batch jobs through the API at $15 per 1M bytes. Above 300 minutes the API route is usually the cheaper one, with the subscription paying for the editing surface rather than the audio.

Before you pay, confirm two things: that the plan you are buying includes a commercial licence for the voices you will actually use, and that any cloned voice has documented consent from the speaker, since you will need that paperwork again if you ever switch vendors.

👉 [Check the current Fish Audio plans and start on the tier that matches your output](https://fish.audio/plan?fpr=updths)
