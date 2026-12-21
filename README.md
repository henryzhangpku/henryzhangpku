## Henry Zhang

I build trading platforms and then I run them. The engineering is the easy half; deciding
what should exist, and what should never ship, is the job.

Fifteen years building the production systems behind systematic investing — data platforms,
research platforms, and live trading pipelines. Eight years at **BlackRock**, then **PIMCO**
and **TCW**. Now Director of Trading and Markets at **Innovent Capital Group**, building the
firm's AI-native trading platform, and founder of [**QuantSignals**](https://quantsignals.xyz).

Three times over, the same problem: closing the gap between quant research and production,
so researchers can ship models without an engineering bottleneck in the way.

The trading side is the point: one code path from backtest to live, risk that fails closed, and
research that is allowed to say "no edge" before money finds out.

**Start here**: three projects, each solving a different problem, each with a live page or code you can try:
[autonomous-quant-researcher](https://henryzhangpku.github.io/autonomous-quant-researcher/) (deciding what is true: an LLM proposes, code decides) ·
[research2prod](https://github.com/henryzhangpku/research2prod) (shipping it: research code that is already production code) ·
[mft-engine](https://henryzhangpku.github.io/mft-engine/) (running it: one Rust code path for backtest and live)

### Featured: Awesome Rattle Finance

Eight open-source browser labs for exploring drawdown, portfolio risk, valuation, and market simulation. The examples are educational and use WebAssembly, with no signup or API key.

[Explore the labs](https://henryzhangpku.github.io/awesome-rattle-finance/) · [View source](https://github.com/henryzhangpku/awesome-rattle-finance)

### Papers

November and December 2026, Henry Zhang, Independent Researcher. Each one pre-registered, with the code public.

- **[Hard to Fool: A Bounded LLM Research Loop for Quantitative Finance, and What Two Dozen Campaigns Found](https://arxiv.org/abs/2611.06607)** · [arXiv:2611.06607](https://arxiv.org/abs/2611.06607) · [SSRN](https://ssrn.com/abstract=7682019)
  An LLM proposes trading hypotheses, trusted code decides, and most of what two dozen campaigns found was a documented no.
- **[Short Windows, Unmodelled Costs, Unknown Cutoffs: A Pre-Registered Evidence Audit of 91 LLM Trading Papers](https://arxiv.org/abs/2611.18934)** · [arXiv:2611.18934](https://arxiv.org/abs/2611.18934) · [SSRN](https://ssrn.com/abstract=7687481) · [data and code](https://github.com/henryzhangpku/llm-trading-evidence-audit)
  Of 75 papers with a trading test, half deduct no costs, the median test window is 12 months, and 98% of those whose test may overlap the model's training data do not control for it.
- **[Testing the Premises Behind Popular Technical-Analysis Scripts under Pre-Registration](https://arxiv.org/abs/2612.02302)** · [arXiv:2612.02302](https://arxiv.org/abs/2612.02302) · [SSRN](https://ssrn.com/abstract=7687483)
  The shared premises behind popular drawn indicators (Fibonacci levels, regression channels, ribbons, squeezes), each tested with one frozen rule: none is supported, and every one did worse than being long in validation.
- **[The Zero-Days-to-Expiry Put-Credit Premium from Traded Option Bars: Real, Mostly Not Drift, and Priced by First-Day Shocks](https://ssrn.com/abstract=7687498)** · [SSRN](https://ssrn.com/abstract=7687498)
  Priced from traded option bars, the 0DTE SPY put-spread premium is real and mostly not market drift, but it misses the pre-registered bar because its losses come on the first day of shocks nobody forecasts.
- **[Options Flow in Spot Crypto ETFs Does Not Predict the Weekend: A Pre-Specified Null, a Contrarian Lead, and a Frozen Forward Test](https://arxiv.org/abs/2612.02319)** · [arXiv:2612.02319](https://arxiv.org/abs/2612.02319) · [SSRN](https://ssrn.com/abstract=7758278) · [frozen forward rule](https://osf.io/kbfma)
  Friday options flow in spot bitcoin and ether ETFs does not predict the weekend move; one contrarian lead on the two-week ether return is frozen as a rule and judged once, about two years out.
- **[When Not to Price an IPO: A Gated Conformal Band for the First Close, a Reference That Still Stands, and One Pre-Registered Forward Case](https://ssrn.com/abstract=7732761)** · [SSRN](https://ssrn.com/abstract=7732761) · [forward plan](https://osf.io/hb7e4)
  On 428 US listings the plain reference (offer price plus a constant band) beats the model, and a gate refuses when the record is thin; in the one forward case, Anthropic's first close of $97.17 landed inside the band published before the open.

Work in progress, registered on OSF before any outcome is scored:

- [Do GPU Rental Prices Lead Consensus Revisions? A Registered Report with a Hash-Chained Protocol](https://osf.io/3hru9) (Stage 1 registered report)
- [A Pre-Registered Forward Test of an LLM News Reader in Event Contracts](https://osf.io/qu983) (pre-registration)
- [Can an LLM Turn Published Trading Rules into Faithful Code?](https://osf.io/68mte) (pre-registration)
- [Frozen Forward Rule: Options Flow in Spot Crypto ETFs and the Two-Week Ether Return](https://osf.io/kbfma) (frozen forward rule)

**Service:** Programme committee (reviewer), [AAAI-27 Workshop on Foundation Models and Generative AI for Finance (FinFM)](https://finfm.finhorizons.org/)

### Autonomous Quant Researcher

An LLM proposes trading hypotheses; trusted code decides whether they are true.
My own idea: an autonomous quant researcher, a bounded research loop that
borrows the fixed experiment contract of Karpathy's `autoresearch` and the
loop-as-artifact discipline of Loop Engineering, then adds what finance forces
on you: the model never writes code (declarative JSON
hypotheses, trusted interpretation), three chronological stages with a one-use
holdout, acceptance as a gate set rather than a metric, admission-time
de-duplication, and a hash-chained ledger that keeps every refutation.

Most of what comes back is a documented no, and the ledger keeps those too — a
refutation nobody wrote down gets rediscovered, at cost, by the next person.
**Now open source**: the runner, the declarative contract, fixed validators,
the options backtest mechanics, a public pre-registration with its
hash-chained ledger, and 500+ tests that need neither network nor keys.

**[→ github.com/henryzhangpku/autonomous-quant-researcher](https://github.com/henryzhangpku/autonomous-quant-researcher)**

**Paper:** [Hard to Fool: A Bounded LLM Research Loop for Quantitative Finance, and What Two Dozen Campaigns Found](https://arxiv.org/abs/2611.06607) (arXiv:2611.06607, November 2026; also on [SSRN](https://ssrn.com/abstract=7682019), doi:10.2139/ssrn.7682019)

---

### research2prod — research to production, with no handover

The guided self-service model from my PIMCO work, rebuilt in the open. A researcher who can write working Python
still has no idea what happens after "the backtest looks good" — and the
usual answer is a quant developer rebuilding the signal from a notebook,
followed by weeks of finding out why the two disagree. `research2prod` removes the
conversion step entirely: the project template makes the research code
already be production code. One decorator, an as-of view a signal cannot
reach past, data contracts, a mechanical promotion gate (look-ahead,
determinism, declaration, contract, backtest floors), an immutable
certificate with a golden output, and `research2prod export` — a deployable bundle
with a runner, a Dockerfile and a schedule, generated without translating
anything. Every command ends by naming the next one.

**[→ github.com/henryzhangpku/research2prod](https://github.com/henryzhangpku/research2prod)**

---

### mft-engine: mid-frequency trading, reasoning signals gated by code

The systematic-trading discipline from my PIMCO work, on a modern Rust stack: an engine for mid-frequency trading, where decisions are made on minute
bars and positions last minutes to hours. The reasoning signals come from where
markets now talk: live Kalshi strike ladders turned into an implied
distribution, and public posts scored by a fast System One classifier at
about 120 ms a post. Code, not the model, decides.

One event loop runs backtest and live paper alike, so research and production
cannot disagree. Risk fails closed; replay is deterministic to the decision
fingerprint; every idea tried goes on a hash-chained experiment ledger, kept or
killed; and a test fails the build if an order path or a secret ever appears.
The engine decides in about 2 microseconds.

It reads 331 live perpetuals across five venues and where the top wallets are
positioned. Results after costs are published as they came out.

**[→ Live demo, and the code](https://henryzhangpku.github.io/mft-engine/)**

---

### Two books on trading

<table>
<tr>
<td width="50%" valign="top">
<a href="https://www.officialhenryzhang.com/books/art-of-options-war"><img src="https://pub-aa4f5218b3ce4b3abd876680f0ff5545.r2.dev/books/art-of-options-war/cover.jpg" alt="The Art of Options War" width="160"></a>
<br><br>
<b><a href="https://www.officialhenryzhang.com/books/art-of-options-war">The Art of Options War</a></b> · 期权兵法
<br>
Sun Tzu's thirteen chapters, read from both ends of one defined-risk options ticket: the credit-spread seller and the option buyer. The second edition absorbs <i>The Options Underwriter</i> and <i>The Counted Trade</i>.
</td>
<td width="50%" valign="top">
<a href="https://www.officialhenryzhang.com/books/tao-of-trading"><img src="https://pub-aa4f5218b3ce4b3abd876680f0ff5545.r2.dev/books/tao-of-trading/cover.jpg" alt="Slow Is Fast: The Tao of Trading" width="160"></a>
<br><br>
<b><a href="https://www.officialhenryzhang.com/books/tao-of-trading">Slow Is Fast: The Tao of Trading</a></b> · 慢就是快：交易道德经
<br>
Laozi's eighty-one chapters, read for the active and AI trader: one verse, one lesson, one story. Complete.
</td>
</tr>
</table>

Both bilingual (English and Chinese) and free to read in the [Henry Zhang Books app](https://apps.apple.com/app/id6792229566). No forecasts, no signals, no performance claims.

---

### Other languages

For reference, the same discipline outside Python, each with a live page: [tickforge](https://henryzhangpku.github.io/tickforge/) (C++20 tick store and parameter sweeps) · [java-bidder](https://henryzhangpku.github.io/java-bidder/) (Java 21, hard-deadline bidder) · [rails-nl-screen](https://henryzhangpku.github.io/rails-nl-screen/) (Rails 8 plain-English screen).

---

### Selected repositories

| | |
|---|---|
| **[autonomous-quant-researcher](https://github.com/henryzhangpku/autonomous-quant-researcher)** | An LLM proposes trading hypotheses, trusted code decides — staged holdouts, gate sets, and a hash-chained ledger of every refutation. Paper: [arXiv:2611.06607](https://arxiv.org/abs/2611.06607), [SSRN](https://ssrn.com/abstract=7682019) |
| **[research2prod](https://github.com/henryzhangpku/research2prod)** | Write the signal once; it is already production code — the guided bridge from quant research to a scheduled, audited job |
| **[mft-engine](https://github.com/henryzhangpku/mft-engine)** | Mid-frequency trading in Rust: Kalshi probability ladders and classifier-scored posts as signals, code as the gate, one code path for backtest and live paper, an experiment ledger |

Everything else is on [the repositories tab](https://github.com/henryzhangpku?tab=repositories).

---

### Background

| | |
|---|---|
| **Innovent Capital Group** | Director of Trading and Markets — AI-native trading platform (Dec 2026 – present) |
| **QuantSignals** | Founder — AI market research, trading signals and the FST trading agent (Mar 2025 – present) |
| **TCW** | Lead Quantitative Engineer, VP — Systematic Insurance Solutions platform (Jun 2025 – Nov 2026) |
| **PIMCO** | Quantitative Developer / Architect, VP — systematic futures & FX trading (Mar 2023 – Feb 2025) |
| **BlackRock** | Quantitative Developer, VP — systematic equity signals, 8 years |
| **Morgan Stanley** | Commodities Developer — trading systems, Shanghai / Singapore |

MS Software Engineering, Peking University · BS Computer Science, Nankai University

---

[LinkedIn](https://www.linkedin.com/in/henryzhang99/) · [Substack](https://henryzhang.substack.com) · [officialhenryzhang.com](https://www.officialhenryzhang.com/) · [ORCID](https://orcid.org/0009-0000-1891-3607) · [SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=3016152) · [arXiv](https://arxiv.org/a/zhang_h_21)
