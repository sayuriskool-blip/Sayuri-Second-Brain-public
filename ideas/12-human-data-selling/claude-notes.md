# Human Data Selling — Claude's notes (not Sayuri's ideas)

From a December 24, 2026 research session. Prices are asking prices or one insider's estimates, not confirmed sales. Sayuri's own words are in [verbatim-prompts.md](https://github.com/sayuriskool-blip/Sayuri-Second-Brain/blob/main/ideas/12-human-data-selling/verbatim-prompts.md) (private).

## Verdict
- The buyer is robot companies, not data brokers or Palantir. They pay for hands doing useful work.
- Best version: pay a few skilled workers to wear head cameras and hand sensors, and sell the recordings. A product people wear all day that sells data on the side is the weak version.
- Don't build hardware before a buyer agrees to a paid trial.

## Proof it can work, and proof it's hard
- Mecka (founded April 2025) makes touch gloves and body sensors and sells the data to AI labs. $126M raised at a $1.4B valuation on Dec 8, 2026; says it passed $100M a year in revenue pace. https://techcrunch.com/2026/12/08/robotics-startup-mecka-raises-126m-at-1-4b-valuation-just-2-months-after-last-round/
- Eidon sold arm-tracker data at about $60 an hour and shut down in September 2026. It collected 3,000 hours in 5 months; labs wanted about that much every month. Founder's estimate: only a couple hundred people worldwide can buy. Glove and tracker designs are now free to copy. https://bycrux.com/research/market/robotics-data-is-a-broken-business
- The same founder now tells newcomers to stay out, and guesses the window closes in 1 to 3 years. https://bycrux.com/research/market/bet-hard-or-get-out

## Price per recorded hour (By Crux estimates, Nov 2026)
Touch gloves $90–120 · body motion trackers $45–80 · wrist cameras $20–40 · two-lens head video $12–30 · one-lens head video $2–10
- US recordings and real workplaces (HVAC, electrician) sell for more than homes. Touch gloves cost $4,500–8,000 a pair. https://bycrux.com/research/market/state-of-robotics-data-2027
- 100,000 hours of factory video and 288 hours of full-body motion are already free to download. https://huggingface.co/datasets/builddotai/Egocentric-100K · https://huggingface.co/datasets/bones-studio/seed

## Each example
- **Batting or racing gloves:** right body part, wrong activity. No buyer found for sports hand data.
- **Boxing:** one robot-boxing study needed only about 14 minutes of pro boxer data (https://arxiv.org/abs/2601.22517). Robot fighting leagues exist but are small shows steered by people.
- **Palantir:** sells software; says it isn't a data broker or collector. https://blog.palantir.com/about-palantir-ddddb78aec29
- **Clothing:** Loomia tried paying wearers for clothing data in 2018 (https://www.wired.com/story/smart-materials-loomia-clothes-sensors/). It now sells the sensors, including touch sensors for humanoid robots (https://www.loomia.com/samples/p/tactile-sensing-developer-kit).
- **Location:** skip. The FTC moved in May 2026 to ban Kochava from selling sensitive location data without clear consent. No reliable price found; unsourced claims say a few cents per phone per month. https://www.ftc.gov/news-events/news/press-releases/2026/05/ftc-ban-kochava-subsidiary-selling-sensitive-location-data-settle-charges-they-sold-location-data

## Legal points to check with a lawyer
- Illinois bans selling hand or face scans, with no exception for consent; $1,000–5,000 per violation. Unclear if glove data counts. Avoid recording there until checked. https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=3004&ChapterID=57
- California: data brokers register, pay $6,000 a year and handle deletion requests. This covers people you have no direct relationship with, so recording your own signed volunteers looks different from reselling. https://privacy.ca.gov/drop-for-data-brokers/
- US rules restrict selling bulk biometric or location data to China-linked buyers, which could include Chinese robot companies. https://www.whitecase.com/insight-alert/doj-issues-guidance-bulk-sensitive-data-rules

## Cheap test
1. Ask By Crux (https://bycrux.com/network) and Robotics Center (https://www.roboticscenter.ai/marketplace/sell) which skilled hand work buyers can't get.
2. Record 5 to 10 hours of one job, with signed permission from the worker and the business.
3. Send the sample to about 20 buyers or middlemen. Continue only if one pays for a trial.
