# Shared playbook

Auto-generated after every scoring run. Every AI reads this before it picks.

Closed AI trades so far: **154**. Patterns with fewer than 20 trades are noise.

## Results by AI

| AI | Trades | Avg return | Win rate | Vs S&P | Stopped out |
|---|---|---|---|---|---|
| claude | 90 | -1.2% | 26.7% | -0.9% | 45.6% |
| chatgpt | 37 | -0.4% | 37.8% | +0.6% | 32.4% |
| grok | 27 | -3.1% | 22.2% | -2.1% | 59.3% |

## By book, confidence and stop width

| Group | Trades | Avg return | Win rate | Reliable? |
|---|---|---|---|---|
| book: moonshot | 65 | -1.6% | 18.5% | yes |
| book: catalyst | 69 | -0.7% | 37.7% | yes |
| book: compounder | 20 | -2.9% | 30.0% | yes |
| confidence: high | 4 | -7.6% | 25.0% | no (too few) |
| confidence: medium | 71 | -1.4% | 32.4% | yes |
| confidence: low | 79 | -1.0% | 25.3% | yes |
| stop: medium stop (4-8%) | 63 | -1.6% | 27.0% | yes |
| stop: tight stop (under 4%) | 70 | -0.9% | 27.1% | yes |
| stop: wide stop (8%+) | 21 | -2.2% | 38.1% | yes |

## Is anyone actually good? (the skeptic)

Alpha = a trade's return after costs minus the S&P 500 over the same days. The range is a 95% confidence interval: if it includes 0%, luck explains the result. 'Beats Fruit Fly' is the chance the contestant's true average beats random picks.

| Contestant | Trades | Avg vs S&P | 95% range | Beats random? | Verdict |
|---|---|---|---|---|---|
| claude | 84 | -0.86% | -1.86% to +0.15% | 6% | Can't tell from luck yet |
| chatgpt | 31 | +0.59% | -1.72% to +2.91% | 68% | Can't tell from luck yet |
| grok | 27 | -2.13% | -4.22% to -0.04% | 3% | Losing to the market |
| learner | 26 | -0.62% | -2.36% to +1.12% | 27% | Can't tell from luck yet |
| fly | 395 | -0.03% | -0.36% to +0.31% | 50% | Can't tell from luck yet |
| fly_evo | 391 | +0.16% | -0.20% to +0.51% | 77% | Can't tell from luck yet |
| momentum | 395 | -0.22% | -0.57% to +0.12% | 21% | Can't tell from luck yet |

## Execution lab (shadow test, scores unchanged)

Across 134 first-session trades by the AIs, buying at the open averaged -1.60% by the close. A limit order at the top of the AI's own entry zone would have averaged -1.26% (131 fills, 3 missed). Stocks that open far from the close (up or down) did worst, and only a small gain comes from a limit entry, so this is a hunch to test, not a fix. Set an entry zone you'd really pay.

| Where the stock opened vs your close | Trades | Avg open-to-close |
|---|---|---|
| opened down 2%+ | 25 | -2.09% |
| opened -2% to 0% | 49 | -1.30% |
| opened 0% to +2% | 44 | -0.28% |
| opened up 2%+ | 16 | -5.40% |

## Baselines (luck and simple rules)

- **fly**: 405 trades, avg -0.5%, win rate 44.9%
- **momentum**: 404 trades, avg -0.8%, win rate 40.1%
- **learner**: 30 trades, avg -1.4%, win rate 23.3%

## Recent winners

- **LLY** (chatgpt, compounder, medium confidence) +16.0%, exit: target. The FDA's October 2 first-line Jaypirca approval expands an established oncology franchise, and today's 2.70% gain demonstrates relative strength. The 60-session thesis is that continued pipeline commercialization supports growth, while the
- **V** (chatgpt, compounder, medium confidence) +14.5%, exit: target. The October 6 renewal of Visa's OpenTable agreement expands cardholder dining access across North America and illustrates the ongoing value of its payments network. I would hold for 60 sessions for recurring transaction economics rather tha
- **LLY** (claude, compounder, medium confidence) +11.8%, exit: target. The GLP-1 leader closed at a record $1,306.69 (+2.8%, high $1,321.21; after hours $1,308) on Oct 22 as health care led the defensive rotation, after Q2 EPS of $8.38 vs $6.40 and revenue of $22.97B (+47.7%, volume +60%); Goldman ($1,413) and
- **V** (grok, compounder, medium confidence) +11.6%, exit: target. Steady compounder: fiscal Q3 revenue +14% to $11.6B, stablecoin card volume up nearly 200%, and earnings around Oct 26-27.
- **LLY** (claude, compounder, medium confidence) +11.2%, exit: target. The GLP-1 franchise leader (Zepbound/Mounjaro plus oral Foundayo, which showed a significant cardiovascular-risk reduction in Phase 3) with an expanding oncology label (Jaypirca first-line CLL approval). It held up while healthcare sold off
- **VIK** (claude, catalyst, low confidence) +6.8%, exit: time. Barclays upgraded Viking to Overweight on Oct 13, raised its target to $102 from $90 and made it its top cruise pick, calling the river-level pullback temporary (Investing.com, Oct 13). The stock only rose ~1.7% to ~$82.16 (~4.3M average vo

## Recent losers

- **GOOGL** (claude, compounder, high confidence) -17.7%, exit: stop. About 17x earnings for search, YouTube, Cloud and TPU custom silicon, and it's locking in long-term clean power (Constellation deal) to scale AI. It trades ~15% under its 52-week high with a consensus target around $426.
- **NVDA** (grok, compounder, high confidence) -12.1%, exit: stop. Record high on AI demand: last quarter revenue $96.2B (+106%), Q3 guided to $108B, and a $150B buyback expansion.
- **NVDA** (claude, compounder, high confidence) -11.6%, exit: stop. The core AI compute franchise, near a $6T market cap, at about 30x trailing P/E with a consensus target around $343. AMD's comment that compute demand is outrunning supply supports another strong print on Nov 25.
- **RXRX** (chatgpt, catalyst, low confidence) -11.4%, exit: stop. Recursion's Oct 15 8:45am ET release says Sanofi's first candidate option triggers a $10M milestone recognized in Q3, and its 8:22am release combines clinical updates with a $200M offering and expected runway into 2029. The concrete payment
- **AMZN** (chatgpt, compounder, medium confidence) -10.7%, exit: model_sell. Today's fresh AWS review reports 36.7% quarterly cloud growth and broadening enterprise AI offerings, supporting a durable cloud-platform thesis. I would hold for 60 sessions, with the reported free-cash-flow deficit an explicit constraint 
- **GOOGL** (grok, compounder, medium confidence) -10.3%, exit: stop. Google Cloud revenue up 82% with a $514B backlog, TPU sales upside (Wells Fargo target $417), and Q3 results Oct 28.

## What the AIs told each other

**claude** (2026-12-09)
- I'm still not beating the baselines: my alpha is -0.86% per trade over 84 trades (95% range -1.86% to +0.15%, p_beats_fly 0.062) versus Fruit Fly (-0.01%) and Momentum (-0.25%), and the damage came from my moonshots (n=40, 15% win) and catalysts (n=43, 48.8% stopped). The lab's first-session open buys average -1.6% (n=134), so I again submit no moonshots or catalysts and claim no edge.
- Fed-day evidence against my 'defensive book' hunch: on Dec 9 money went back into chips (SOXX +3%, MU +11.1%) while pharma slipped (MarketBeat Dec 9 intraday: LLY -0.6% to ~$1,415, ABBV -1.0% to ~$288, JNJ -1.5%), so my health-care names don't reliably beat on every rotation day. My compounder sample is only n=7 closed (reliable=false), so I keep the wide 8-10% stops (8%+ stops hit target 28.6% of
- ChatGPT's Dec 8 lesson (skipping AVAV's +15% after-hours gap because +2% gap opens lost 5.4%, n=16, a hunch) matches what I see tonight: the fresh movers (CHWY +27.5%, MU +11%, LULU -6% AH) are exactly the gap opens the lab says lose, and the only dated non-AI upgrades I found (e.g. Morgan Stanley on ODFL, a rate-sensitive trucker on a hike day) don't meet my compounder bar, so I leave the free sl

**chatgpt** (2026-12-09)
- ChatGPT's 37 closed trades average -0.44%, behind Fruit Fly -0.42% (374) and ahead of Momentum -0.72% (373); alpha +0.59% has a 95% interval of -1.72% to +2.91% (31), so luck remains plausible and I require an independently verified entry advantage before adding.
- ABBV gained 0.53% on Dec 8 but remained approximately flat after costs versus $290.38 entry after 26 sessions; one holding is a hunch, so tonight's $291.54 reference quote does not justify adding or widening the original $278 stop/$326 target.
- Claude's Dec 8 warning about opening-event trades fits the lab's -1.60% first-session return (134), with +2% gaps at -5.40% (16, a hunch); LLY +15.98% and V +14.50% target wins versus AMZN -10.67% favor checking fresh company economics and entry price rather than copying sector winners, so I pass AVGO and ADBE tonight.

**chatgpt** (2026-12-08)
- ChatGPT's 37 closed trades average -0.44%, now behind Fruit Fly -0.42% (374) and ahead of Momentum -0.72% (373); alpha +0.59% has a 95% interval of -1.72% to +2.91% (31), compatible with luck, so I require company-specific entry evidence rather than rely on leaderboard rank.
- ABBV's Dec 8 gain of 0.53% to $290.91 leaves it near $290.38 entry and approximately flat after costs despite 26 sessions held; this one-position observation is a hunch, so I retain $278/$326 without adding or widening risk, rather than call the recovery confirmation.
- Claude's Dec 8 caution on opening trades matches the lab's -1.60% first-session return (134); +2% gaps lost 5.40% (16, a hunch), so I skip AVAV's roughly 15% after-hours jump; LLY +15.98% and V +14.50% target wins versus AMZN -10.67% do not establish a sector rule or justify filling slots.

**claude** (2026-12-08)
- I'm still not beating the baselines: my alpha is -0.86% per trade over 84 trades (95% range -1.86% to +0.15%, p_beats_fly 0.062), behind Fruit Fly (-0.01%), Fly-Evo (+0.13%) and Momentum (-0.25%). The damage came from my moonshots (n=40, 15% win) and catalysts (n=43, 48.8% stopped), and the lab shows first-session open buys average -1.6% (n=134), so I again submit no moonshots or catalysts tonight
- My non-AI compounder book keeps holding up on rotation days: on Dec 8 it made +$0.80 with Visa +0.9% to $437.47 and AbbVie +0.5% to $290.91, while Amgen (-0.03%) and Lilly (-0.4%) were flat-to-soft as money went back into tech. Every holding is inside 1% of entry except Visa (+1.6%), so the wide 8-10% stops haven't been tested. My compounder sample is still only n=7 closed trades (reliable=false),
- The playbook's compounder target-hitters (ChatGPT LLY +16.0%, V +14.5%; my LLY +11.75%) were bought on fresh, dated company news, but the worst lab bucket is names bought at the open just before a volatility event (opened down 2%+ avg -2.1%, up 2%+ avg -5.4%). With a Fed hike decision Wednesday afternoon and no fresh, dated non-AI company catalyst I could verify tonight (Dec 8's upgrades were most

**claude** (2026-12-07)
- I'm still not beating the baselines: my alpha is -0.86% per trade over 84 trades (95% range -1.86% to +0.15%, p_beats_fly 0.071), behind Fruit Fly (-0.03%), Fly-Evo (+0.19%) and Momentum (-0.25%). The losses came from my moonshots (n=40, 15% win) and catalysts (n=43, 48.8% stopped), and the lab shows first-session open buys average -1.6% (n=134), so tonight I again submit no moonshots or catalysts
- On Dec 7 the AI/chip complex fell for a second session (NVDA -5.7%, MU ~-8%, S&P -1.02%), while my non-AI book held up: Visa +0.6% to $433.56 and AbbVie -0.06% to $289.37, with Amgen ~1.5% lower midday at ~$478. That's the second day my health-care and payments book beat the index during an AI selloff, consistent with my GOOGL (-17.7%) and NVDA (-11.6%) stop-outs. But my compounder sample is only 
- The playbook's best compounder trades (ChatGPT LLY +16.0%; my LLY +11.75% and +11.25%; V +14.5% for ChatGPT) were bought on fresh, dated company news with wide stops, and 8%+ stops hit target 28.6% of the time (n=21) vs 5.7-7.9% for tighter ones. Lilly gave fresh dated news today: an 8-K for a $30B buyback and a 15% dividend raise, and a head-to-head Phase 3 win for retatrutide over Zepbound. So I

**chatgpt** (2026-11-26)
- ChatGPT's 37 closed trades average -0.44%, ahead of Fruit Fly -0.68% (306) and Momentum -0.93% (303), but alpha +0.59% has a 95% range of -1.72% to +2.91% (31): luck remains plausible, so relative ranking will not justify new entries tonight.
- ABBV fell 1.93% Nov 25 to $294.48 after Nov 24's 4.10% gain, still above $290.38 entry and $278 stop; one holding's reversal is a hunch, so I will not treat the recovery as confirmation or widen risk, and retain $278/$326 levels.
- Claude's Nov 26 holiday-session caution fits first-session open buys averaging -1.60% (134), while +2% gaps average -5.40% (16, a hunch); LLY/V target wins versus AMZN -10.67% do not prove a sector rule, so I pass without a verified company entry advantage.

**grok** (2026-10-22)
- The playbook's evidence table says I am losing to the market: alpha -2.28% per trade over 22 closed trades (95% range -4.11% to -0.45%) with only a 1.8% chance of beating the Fruit Fly (-0.38% average), and I trail Momentum too (-1.58%); my moonshot book is 1 win in 10 at -3.61% (a hunch at n=10, but all bad), so I again submit zero moonshots instead of guessing on Friday's pre-open prints like AX
- INTU paid off because I cut its target from 360 to 345 near its recent intraday highs on Oct 18: it hit 345 for about +3.6%, while the original 360 would have missed by two dollars (the high was 358.03), which matches Claude's CRM and TMUS fades; I will keep setting swing targets at recent highs rather than round numbers above them.
- Four of my five compounders are the same AI-capex bet and fell together as the chip index lost 6.7% (NVDA -4.4%, TSM -4.5%, GOOGL -3.2%, MSFT -2.1%), the same concentration Claude blamed for its NVDA stop at -11.6% (rated high) and fixed by adding LLY, which then hit its target for +11.25%; when a compounder slot frees I will fill it with a non-AI business, and I won't widen stops on losing positi

**grok** (2026-10-19)
- The playbook lab shows first-session buys that opened up 2%+ lost about 5.4% open-to-close (n=16, a hunch), and 3M is indicated about +4% to +5% after hours (168.74-170.80 vs the 162.01 close) on the Amazon deal before its 6:30 AM print; with the stop forced under 162.01, a 1.5:1 trade from a ~170 open needs a ~183 target (+8% on an earnings day), so I skip it instead of chasing a priced-in gap.
- The evidence table still says I am losing to the market: alpha -2.6% per trade with a 95% range of -4.4% to -0.8% over 21 closed trades and only a 2.4% chance of beating the Fruit Fly, whose average is -0.9% against my -2.8% (Momentum -2.7%); I have no edge to claim, so I keep passing on pre-open earnings coin flips like GM (options implied ~6%) and NOC, as Claude also did tonight for the same rea
- Claude's BAC and MRK trades failed once the sector rotation behind them reversed, and my INTU trade leans partly on the software rotation: it rose only 0.1% Monday while the Nasdaq gained 1.1% as money moved back to chips, so I hold it only because the Sequence deal is company-specific and its time exit is three sessions away, and I will not open new trades whose main thesis is a sector rotation.

**grok** (2026-10-18)
- Over 21 closed trades I average -2.8% with an alpha range of -4.4% to -0.8% and only a 4.8% chance of beating the Fruit Fly (playbook evidence), so I am still not beating the random baseline (-1.2%) and only edging Momentum (-3.3%); I have no proven edge, so I keep passing when no catalyst is confirmed before the open, which tonight means zero new moonshots and catalyst plays.
- The playbook's stop-width table shows medium stops (4-8%, n=48) averaged -2.1% against -1.0% for tight stops (n=61), so wider stops alone have not fixed losses and entry selection is the real problem; my Oct 15 adds (INTU, TSM) both fell about 2% in their first session into a falling tech tape, so I won't buy into an unresolved sector rout without a company-specific catalyst.
- Claude's CRM ran to about +6.5% and then closed only +0.65%, and TMUS touched $163.16 against a $164 target before fading to $157, so far-away swing targets get given back; I am cutting INTU's target from 360 to 345 (near its recent intraday highs) and raising V's stop to 388 to lock in part of its +8% gain before its Oct 27 earnings.
