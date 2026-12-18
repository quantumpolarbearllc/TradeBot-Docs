# BRIEF — read this first

**Last updated:** 2026-12-17 · **Phase:** M3 has run — **small, real in one half, and never tested out of sample**; paper trading is enabled and has traded on every weekday since 2026-12-15; the clean-day count is 2 of the 20 needed; the SEC's daily filing index was late, not stopped (corrected 2026-12-17)

This file exists so a Claude Desktop session (or any collaborator) can get
fully current in one read, with no prior context and nothing pasted in.

**If you are Claude Desktop:** you are the reader, not the writer. Claude Code
owns the repository. Anything you produce comes back as a file the owner drops
in — see §8.

---

## 0. If you read nothing else

> **Correction, 2026-10-04.** This file said from 2026-09-08 that M3's one
> positive result was "a pooling artifact". **That was withdrawn on 2026-09-10**:
> the test that produced it was measuring its own panel reconstruction, not the
> signal, and this public copy went four weeks without the correction. The
> private decision log carried it the whole time; this file did not.

> **Correction, 2026-11-21.** Until today this section said the strategy
> "clears IWM up to roughly a $1M book". That was measured with a rule the live
> system cannot follow: the backtest could buy a name it already held. Under the
> live rule, at live's fill delay, **no book size tested clears the index.**
> The figures below replace it.

**The answer is not "no". It is "small, real in one half, and never tested out
of sample".**

Restricted to the small-cap band the system is specified for, the signal set
beats random selection from the same eligible universe — across six cost models
spanning a tenfold range, because the two arms turn over at the same rate and
cost cancels in the difference. **But under the original backtest rule the
effect was ~0 in 2016-2020 and ~+4pp in 2021-2026.** An effect present in one half of its own sample is not
dependable, and a power calculation says the period split could never have told
either way: distinguishing this effect from zero on live returns would take
over twenty years.

**Then the backtest was made to trade the way live can, and half the effect
went.** The backtest had been re-buying names it already held: 37% of the
signal arm's opens. Live cannot do that. Refusing them keeps **44-49%** of the
selection effect. With that rule and a one-session fill delay together, the
signal set beats random selection by **+0.60 to +0.80 percentage points a
year** across six cost models. Before, it was +2.10 to +2.36. By half, it is
now −0.52 to −0.75 in 2016-2020 and +1.66 to +1.96 in 2021-2026.

**Against the index, no sized book clears it at live's delay.** The signal
arm's median is 11.21%/yr at $250k, 10.63% at $1M and 8.88% at $5M, against
IWM's 11.51%. Only the cost floor, quoted spread with no market impact, clears
it: 11.92%. The book size and the cost constant are one parameter, so every
figure names its book.

**The paper stage will run a $12,000 book.** At about $100 a position, that was
chosen as the smallest book where all 120 positions can hold at least one whole
share of nearly every eligible name. It is also the size of the first
real-money stage that runs the full specification.

> **Correction, 2026-11-21.** That reasoning assumed orders in whole shares. The
> execution path sends **fractional** share quantities at every book size, so a
> $100 position in a $40 name is an order for 2.5 shares. The broker accepts
> fractional orders only for names it flags as fractionable (**ASSUMED** from its
> documentation). How many candidates carry that flag had never been measured.
> **Measured the same day: 0.70% of candidate-days are not fractionable** (3 of
> 429, over 60 sessions), against a 5% line registered before the run. The
> eligible band is 2% non-fractionable and the whole priced universe 39%, so
> coverage is best where the strategy trades. Re-run on 2026-11-24 against the
> current panel, it measured **0.96%**, also within the line. The broker's minimum fractional
> order size is not in its catalogue and is still unmeasured, so a book below
> $12,000 remains unsettled.

**Capital grows by raising the book size, never by topping up.** When money is
added, new positions open at the larger size. Held positions keep their size
until they exit at the end of the holding period, so the whole book catches up within one
cycle. Nothing re-buys or resizes a held name, so this does not conflict with
the live rule above. The backtest already sizes positions the same way.
Position count stays at 120 throughout. A book below $12,000 depends on the
same fractionability measurement.

**The execution path now exists and has never placed an order** (§2). It was
built because research had produced a candidate worth operating, under a
written ladder: weeks of paper trading for operations only, then small real
money, because only real fills measure market impact. Returns are a criterion
at no stage — they cannot be, on that power calculation.

**Before any order, six defects between the data and the order were found and
fixed** — among them a price feed asked for data in a format that cost a day of
delay, order records that were written but not committed before sending, a
refresh that never ran so two signal families would silently have stopped, and
share counts that froze at their first fetch. Each was found by measuring, and
each has a test written to fail first.

**If you are asked what to do next:** not a new signal family, cap band,
horizon or ranker — the selection space is already large. The open items are
operational: run the nightly chain once by hand, then dry-run nights, then
paper. Four normalisers took most of the night, and are being made to read only
what is new. The largest, the activist-stake pass, now does: it had been
re-reading all 2.1 million stored filing documents every night to find the 14%
that are stake disclosures (2026-11-24). The price pass now does too: it had
been rewriting every stored bar each night (2026-11-25). So does the
filing-language pass, which now re-reads only companies that filed a new annual
report, and the insider pass (2026-11-26). All four were deployed on
2026-11-26/27 and are not yet measured on a normal night. Together they were
almost six hours of the catch-up night.

> **Found 2026-11-28: the nightly chain had stopped receiving new filings.**
> The SEC publishes its daily filing index at about 22:01 US Eastern. In UTC
> that time moves with daylight saving: 02:01 in summer, 03:01 in winter. The
> chain fired at 02:15 UTC, a time set from three August samples. After the
> clocks changed it asked 45 minutes early. It stored the refusal as "no index
> for that day" and never asked again. Filings stopped at 2026-11-23 for three
> nights while the status check passed. No order was affected, because trading
> is not enabled. The fix re-asks any refusal that came before the index could
> exist and moves the chain to 03:30 UTC. It is written and tested but not yet
> deployed. The two lost business days are recovered automatically once it is
> deployed. The dry runs on those nights planned on stale filings, so they do
> not count as fidelity records.
>
> **Update 2026-11-29.** Deployed 2026-11-28. Both lost days are recovered
> (4,899 and 4,565 filings), and the panel is current to 2026-11-27. The fix
> had its own flaw: it treated Sunday's routine refusal as a missing day. That
> would have stopped every Monday's run and every run after a holiday. It was
> found on the first weekend, before any Monday it would have hit, and has
> been corrected. With the four normaliser speed-ups deployed, the whole nightly
> chain took 1 hour 33 minutes on 2026-11-28, against a 9.5-hour window. That
> was one fairly light night.

> **Update 2026-12-02: paper trading is switched on.** The first session is
> 2026-12-03, before the US open. It begins the paper stage's count: twenty
> consecutive clean trading days and at least four calendar weeks. The stage
> tests operations only (orders fill, reconcile and stay idempotent). Its
> returns are not a criterion. The conditions set before it started were all
> checked first. The nightly chain completed four nights, and the last
> finished by 05:20 UTC. Each night's rehearsal passed every guard. On
> 2026-12-01 the rehearsal planned exactly the eight names the backtest's own
> code selects for that date. That check reads the same stored tables as the
> backtest; it is not an independent rebuild of the universe.
>
> One question for any later real-money stage was found and not yet decided.
> The risk gate stops new entries after a 15% fall from peak equity, and the
> backtest has no such halt; its worst drawdown is about −43%. In a live
> account the halt would stop buying where the backtest kept going, so live
> and backtest would diverge by design. In the paper account it cannot
> trigger, because the account holds more than the book.

> **Update 2026-12-03: the first session halted, correctly, and placed
> nothing.** The broker listed an order this system had no record of: a
> one-share SPY order from 2026-08-10, cancelled and never filled, left by the
> previous build on the same paper account. Any unrecorded order halts trading
> by design, and the check was not weakened. A new, empty paper account
> replaced the old one, and the count starts on 2026-12-04. The finding: the
> nightly rehearsal never ran the reconciliation step, so four clean
> rehearsals could not have caught this. Making the rehearsal reconcile
> without writing anything is proposed and not yet built.
>
> **Update, same day.** Built and reviewed. Building it turned up an older
> defect. The risk gate always approves exits, but the nightly rehearsal
> failed whenever the gate would refuse a new purchase. A failed rehearsal
> writes no success marker, and the trading session will not start without
> one. So on a day a loss limit, the drawdown limit or the kill switch
> blocked new buys, no session would have run, and no position could have
> been sold. The book has always been empty, so it never happened. Now the
> rehearsal fails only on what would halt the real session, and it checks
> reconciliation without writing anything.

> **Update 2026-12-07: the first counted session traded.** On 2026-12-04 the
> paper account sent seven purchases, and the account's cash and positions are
> consistent with all seven having filled. Their reconciliation runs at the
> start of the next session, 2026-12-07, and the day counts as clean only once
> it does. **They were sized for a $10,000 book, not the planned $12,000**,
> because the configuration held a hand-set value. The code did what the
> configuration said, and which names were bought does not depend on book size.
> It is recorded as a configuration incident, not a defect, so the day counts.
> The value is now $12,000, and the seven smaller positions are left to close
> on their normal schedule. The nightly rehearsal now checks reconciliation
> (the fix above is running). Cash fell about 2.3% more than the seven
> quantities were worth at the open. That is one day of paper fills, and no
> cost is concluded from it.

> **Correction, 2026-12-10: no session has run since 2026-12-04, because of a
> defect in the nightly rehearsal.** The update above expected the seven
> purchases to be reconciled on 12-07. That session never started, and neither
> did the three after it. The rehearsal checks reconciliation and then undoes
> what it wrote, as intended, but it compared positions *after* undoing it. So
> every share the account held looked unexplained, the rehearsal failed, and a
> failed rehearsal blocks the trading session. Only the session records
> reconciliation permanently, so it could not clear itself. The positions
> themselves matched the orders exactly. This also corrects the claim two
> updates up that the rehearsal "fails only on what would halt the real
> session": it did not.
>
> A second defect sat behind it: the session counted outstanding orders before
> reconciling them, so on any day following a purchase it would have refused
> every new one. Sales were unaffected. Both are fixed, and no risk limit
> changed. Neither was caught because every test of the rehearsal used an
> account holding nothing, and the session itself had no test. **It is a
> defect, so the count of clean days goes back to zero.**
>
> **Trading does not resume yet.** The SEC has published no daily filing index
> (the `master` file) after 2026-12-04, as its own directory listing showed on
> 12-10, and the nightly chain stops when a feed has been silent for more than
> three days. A chain that stops for any reason also sends no sales; none is due
> for about three months, and whether that should change is undecided.

> **Update, 2026-12-14: the missing index is not on our side, and a substitute
> is now read.** The SEC refuses the `master` file for every date after 12-04
> with the error its storage returns for a file that does not exist, while the
> same request for 12-04 still succeeds. Its directory listing has no `master`
> file after 12-04, but it does have the `company` file, the same index sorted
> by company name, for 12-07 to 12-11. The two were compared on 5 dates that
> have both: they list the same filings. One difference: `company` keeps only
> the first 15 characters of a form name. Three rare form names are longer
> than that, and no signal reads them. The ownership-stake forms are at most
> 14 characters and arrive whole. The nightly run now reads `company` when
> `master` is refused, and goes back for the missed dates on its own. This
> is an infrastructure failure, so the count of clean days pauses rather than
> resets; it was already zero. Not yet deployed.

> **Correction, 2026-12-17: the SEC did not stop publishing the `master`
> index. It published it late.** The update above said the file stopped after
> 12-04. All five missing days (12-07 to 12-11) appeared together at 02:50 UTC
> on 12-15, six to ten days late. The nightly run read them 43 minutes later,
> on the first night after the substitute was deployed. Each has the same number
> of distinct filings as the `company` file had for that date, on 5 of 5 (counts
> compared, not lists). So the substitute has not yet been needed. It has only
> been refused, for weekend dates. The path that reads it has run only in
> tests, and will run for real the next time the SEC is late. Why the files were
> late is unknown.
>
> **Paper trading has resumed.** Sessions ran on 12-15, 12-16 and 12-17 and
> sent 10, 9 and 12 purchases of about $100 each ($12,000 / 120 positions).
> The seven purchases of 12-04 are now reconciled. On every decision date so
> far (4 of 4), the names bought are exactly the backtest panel's candidates
> that day, minus names already held. Every order is paper, and none has
> failed. Days 12-14 and 12-15 are fully reconciled, so **the clean-day count
> is 2**. The third depends on the 12-18 session reconciling the 12 purchases
> of 12-16. Purchases have filled at $99.77–$106.03, because the quantity is
> fixed from a price taken before the open. No return is concluded from a few
> days of paper trading.

Every pre-registered test has run. **There is still no out-of-sample test of any
kind**; a genuine one needs pre-2016 delisted-inclusive price data this project
does not hold.

---

## 1. What is being built, in one paragraph

A daily-rebalance research and execution system for **US small-cap equities**
(120 names, adopted on a test; originally 40–60). It reads **SEC filings primarily** and news secondarily,
derives point-in-time features, and runs a deterministic strategy to produce a
target portfolio. Orders pass a turnover budget, a risk gate, and a human
approval gate before reaching the broker. It is a **drift-capture system** —
signals play out over weeks, not hours. **v1 contains no LLM at all.** Sequence
is backtest → paper → small live → scale.

## 2. Where things stand

| | Status |
|---|---|
| Design | **Complete** through the 148th decision. The ten open questions now carry dispositions — one is answered, one is partly answered, the rest are moot rather than resolved — see §5 |
| Feed measurement | **Complete** — five feeds measured against live APIs |
| Literature review | **Complete** |
| Droplet | Hardened, 100 GB volume, stack running. **Nightly timer running since 2026-11-24; trading timer enabled 2026-12-02. The 12-03 session halted on an order left by the previous build; on a new paper account, the first counted session was 2026-12-04 (seven paper purchases). No session ran again until 2026-12-15; sessions have run every weekday since (§0).** *Corrected 2026-11-28:* this row still said the timer was paused after it had been enabled. From 11-25 to 11-28 the nightly chain ran without new filings (§0) |
| **M1 — ingest → raw store** | **Complete.** Both feeds backfilled, arriving daily, gaps visible |
| **M2 — normalise → features** | **Complete.** Normalisation and the Tier A features both — filings, bars, corporate actions, 13(f) share classes, security identity, the 13D/G CUSIP↔CIK edge, the quarterly full index, insider transactions, earnings CAR and filing-language distance |
| **M3 — backtest** | **Run: small, real in one half, never tested out of sample.** See §0. 53,152 logged trials across 134 registrations. The backtest now follows the live rule by default |
| **M4 — paper** | **Built; paper trading enabled 2026-12-02. First session 2026-12-03 halted correctly on a stale order; first counted session 2026-12-04: seven paper purchases, sized for $10,000 rather than $12,000 by a configuration value since corrected. A defect in the nightly rehearsal blocked every session after it; fixed 2026-12-10, and the clean-day count went back to zero. Sessions resumed 2026-12-15; the count is 2 (2026-12-17).** Risk gate, idempotent order log with the mode recorded and committed before each send, broker reconciliation that halts on any mismatch, a nightly chain that stops at its first failure, and a trading timer that refuses unless that night's chain completed. Dry runs on 2026-09-14 and 2026-12-01 matched the backtest's candidates exactly. **Fractional order sizing measured against the broker's fractionable list: 0.70% of candidate-days not fractionable, within the 5% line** (2026-11-21) |
| M5–M6 — live | Not started. A written ladder of small real-money stages, each an explicit human decision |
| Backtest harness | **Built and used.** Four arms, every run logged, both trial tables append-only by trigger |
| Old repo | Archived. Not a reference for anything |

**The rest of this section is the build history to mid-2026-08, kept for its
reasoning.** Its figures were true when written; current state is §0 and the
table above.

The foundations are the parts every later component sits on: a clock that can
be replayed at a past instant, mode resolution that fails safe to paper,
settings resolved once into a frozen object, and a migration runner that
refuses to re-apply or reorder schema changes.

**Two survivorship holes were found and closed, both the same mistake.** In each
case a *current-state* source was standing in for history, and in each case the
symptom was invisible because the output stayed plausible.

The first was **identity**. Symbol-to-CIK came only from a file listing
companies that trade today, so a symbol could be joined to its filings if and
only if it had not died — 65.9% of priced symbols unreachable, and specifically
the delisted ones. Reading the CUSIP-to-CIK edge out of 13D/G filings, which
state it with a date and survive delisting, cut that to 53.0%, and cut
*identified common stock* from 46.2% unreachable to **13.3%**.

The second was the **filing population itself**, and it was worse because
nothing pointed at it. The filings table was built from an API reachable only
for companies with a ticker today — 7,997 of them. The quarterly index lists
every filer that ever existed, and parsing what was already stored took it to
**548,914 filers over 8,888,946 filings**. Neither hole failed a test; both were
found by asking what a table could not contain.

**Both feeds are collected and current.** Filings metadata for every filer in
the window — 548,914 of them once the quarterly index was parsed, against the
7,997 the per-company API could reach — and the price substrate.

**Two symbol counts appear below and they are not the same thing.** Bars were
*requested* for **47,568** symbols: the union of the broker's asset list, the
EDGAR ticker map, and every ticker-shaped symbol named anywhere in the corporate
actions history. That union is deliberately over-broad, because any filter on
today's exchange or tradability is a survivorship filter wearing a disguise —
the failed banks now sit on OTC and would have been excluded. Of those,
**21,513 actually returned bars**, and that is the priced universe every
percentage below is taken against. It read 21,351 until 2026-08-20, when a
normalisation fix recovered 162 symbols that had no bars at all — so figures
measured before then use the smaller denominator. More than half the union never
traded in the window at all, which is the expected outcome of asking too widely
on purpose. A
scheduled job brings everything forward nightly, catches up dates it missed, and
reports when a date was never requested.

**Normalisation turns those payloads into typed rows.** Filings carry two
timestamps, because a filing is usually known to exist before its 8-K item codes
are — using one timestamp for both would claim knowledge we did not have. Bars
keep raw and adjusted apart, since a split rewrites the adjusted series
retroactively. Corporate actions are mapped onto one shape: the security an
action happened to, and what it became.

**A fourth normaliser reads the 13(f) securities list**, the only source found
that says what a security *is* — common stock, warrant, unit, right — which the
universe screen needs and neither vendor supplies. It is published as a
mainframe report rendered to PDF for 120 of 121 quarters, and the columns are
recovered from each document's own header row rather than from fixed offsets.
Against the single quarter published both as PDF and as authoritative text:
**25,333 of 25,333 records identical**, nothing dropped, nothing invented.

**Identity is built, and building it exposed the largest single problem in the
system.** Bars are symbol-keyed and filings are CIK-keyed, and symbols get
reused — `BBBY` covers two different companies in the window. Reconstructing
that mapping from dated evidence produced a number worth stating plainly:
**14,060 of 21,351 priced symbols could not reach a filing at all, 65.9%**, and
not a random two thirds — the delisted ones.

The cause was structural. Corporate actions state symbol↔CUSIP across 2,120
dated days; symbol↔CIK came only from a current-state file with no dates in it,
so a symbol resolved if and only if it still traded today. That is survivorship
bias arriving through the identity join rather than through a timestamp, against
a band whose membership turns over 2.10×.

**The fix worked.** EDGAR's quarterly full index enumerates filers that no longer
exist, and a 13D/G filing states CUSIP and subject CIK together with a date,
surviving delisting. The backfill of 32,729 filings yielded an edge from **98.6%**
of them — above the 95% a 60-filing sample predicted, which is the rare case here
of a sample proving pessimistic.

| | before | after |
|---|---|---|
| priced symbols unable to reach a filing | 14,060 (65.9%) | **11,317 (53.0%)** |
| identified common stock unreachable | 2,835 (46.2%) | **829 (13.3%)** |
| symbols carrying a CIK | 10,387 | **13,638** |

The common-stock row is the one that matters, because the raw count includes
warrants, units and funds the screen never wanted. And the 10,387 was *exactly*
the size of the current-state ticker file, so every symbol gained beyond it is
one that no longer trades: the feed genuinely reached backwards, which was the
whole argument for enumerating from the index rather than from submissions.

**Those numbers are MEASURED. What they count rests on something ASSUMED, and a
reader of this file alone would not otherwise learn it.** Every figure in the
table above is a real count. But each one assumes the edge named the *right*
company, and that has not been audited.

The extraction has two guards and they cover two of the three failure modes. A
malformed CUSIP is caught by its check digit — that is how `NONEITEM3`, a
fragment of prose the parser stitched together, was kept out. A CUSIP naming two
different companies is withheld rather than resolved to either, and reported:
456 of 13,778, mostly genuine successor entities like a company renaming itself.

**The third mode trips neither guard.** A *real* CUSIP bound to the *wrong*
company yields exactly one company per CUSIP, so the contradiction check never
fires, and the check digit is no defence because the identifier is genuine. It
would look identical to a correct edge from every angle available downstream —
nothing can distinguish a filled company id from an observed one.

It is labelled **ASSUMED** clean, and the reason it is not simply tested is
itself the problem: corroborating an edge against the company's name is only
possible where that company still appears in the current ticker file, which
excludes precisely the delisted names the edge was built to reach. An audit
would bound the error on the population that never needed fixing and say nothing
about the one that did.

If it is wrong, some fraction of 3,689 joins attach one company's filings to
another company's price series — silently, with the output staying plausible.
That is the same shape as the failure this whole rebuild is a response to, which
is why it is stated here rather than left in the decision log.

**It narrows the problem rather than closing it.** 3,401 priced symbols carry no
identity evidence of any kind, and this feed reached none of them and
structurally cannot — its edge carries no symbol, so it only fills in a link that
already half exists. Universe selection, not the identity join, is now the thing
that blocks the first backtest.

**Two questions that were expected to block the backtest were tested, and one of
them dissolved.** Market caps are shares times price, and share counts for dead
companies were believed to be unrecoverable — which would have rebuilt
survivorship bias inside the cap screen, one stage after it had just been
removed from the identity join. Measured over 300 symbol-interval windows
against SEC filings data: names still trading reach usable coverage 58% of the
time, names whose interval ended 45–62%, **with no trend against age**. The gap
is real and roughly uniform. That is precisely what makes it safe to exclude
those names — the cost is universe size rather than correctness — so the
question stopped being a blocker.

**The other one got a number, and it is a large one.** The screen leaves far
more eligible names than the strategy can hold, so something must rank and
select, and that rule is where overfitting lives. Measured: **185 qualifying
events a trading day against 0.67–1.0 open positions — roughly 220 candidates
per slot.** The rule admits 0.45% of what qualifies, every day, which makes it
a bigger determinant of returns than the signals feeding it. It holds under
every slice; the scarcest signal alone, activist stakes, still runs 37 to 1.

An earlier idea — that watching everything and holding whatever carries a live
signal would reduce this to an occasional tiebreak — **does not survive the
measurement**, and is recorded as retracted. That tiebreak fires daily and
rejects 99.5% of candidates; it *is* the ranking rule.

There is also nothing in v1 to rank *by*. Every signal is an event rather than a
score — an item code is present or absent, a form type is or is not activist, an
insider filing is a classification — so any ranking must be invented from
something other than the signal, and scoring with a model is forbidden. The
answer is a pre-registered, parameter-free control: take the day's qualifying
events in descending liquidity until the turnover budget is spent. It is not
neutral, tilting toward the liquid end of the band, and that is stated rather
than hidden. Every richer rule must beat it on logged trials.

**No money is at risk, and the reason changed on 2026-09-13.** Until then it
was structural: every HTTP call in the package was a `GET`, so no order could be
placed in any mode. **That is no longer true** — there is exactly one `POST`,
in the broker client. What replaces absence is enforcement: the mode is paper
unless the setting is exactly `live`; the broker host is derived from that mode
and re-checked against the order's own id; each order's intent, including the
mode, is committed before it is sent; risk limits can only be tightened; exits
are always allowed; and reconciliation against the broker halts on any
mismatch. **No order has been sent in any mode.**

## 3. The eight things that decide everything else

**1. EDGAR covers 100% of the universe; news covers 69%.**
Measured across 103 random small/micro-cap companies over three months: 32 had
zero body-bearing news, and **all 32 still filed**. Small caps file *more* 8-Ks
than large caps. Exhibit 99.1 on an 8-K carries the full press release — 35,102
characters for a $46M company. This is why the system is filings-primary.

**2. v1 needs no model, because every evidence-backed signal is structured.**
Filing-language change is a text *diff*. Insider classification is Form 4 XML
plus history. Activist stakes are a form type. Earnings events are an 8-K item
code. Dropping the model removes an entire subsystem, the API dependency, and
the contamination problem below, while keeping every signal with published
evidence behind it.

**3. If a model is ever added, it may extract but never forecast.**
An LLM's weights contain the future relative to any historical backtest, and
that bias is invisible to every point-in-time control. Extraction of stated
facts is verifiable against the source document; a sentiment score is not.

**4. Transaction costs decide viability.**
Costs run 2–4%/year for the smallest stocks. Measured round-trip cost in the
target band is ~95 bps, converging on the literature. The resolution is
holding period: **decide daily, trade rarely.** Target signals (post-earnings
drift ~60 days, filing-language drift) reward patience.

**5. The price feed has no delisting return — it just stops.**
A failed bank's series ends at $106 after a −60% day; equity actually went to
zero. One name's series ends three months before its bankruptcy filing.
Terminal events are therefore classified explicitly, and **anything
unclassified defaults to −100%** so an unknown outcome can never flatter a
backtest.

**6. Split adjustment is a retroactive revision, so both price series are
required.** One sampled name traded at $1.27 while today's adjusted series
shows $2,540 for that same day. Adjusted prices for returns; raw prices for
sizing and cost. A price floor applied to adjusted data would pass a penny
stock.

**7. Pre-registration, not automation, is the research discipline.**
Unattended *search* destroys the ability to believe any result, because every
trial raises the significance threshold. A hypothesis committed before seeing
the data may run unattended; selecting a winner after seeing results may not.

**8. Twice as many names passed through the cap band as sit in it today.**
Measured: 50 names in band now, 105 in band at some point — 2.10×. A universe
built from today's membership would test roughly **48% of the names that
actually existed**, and specifically the survivors. So the historical filer
population is reconstructed from EDGAR full-index files rather than inherited
from today's asset list. The backtest window is **2016-01-04 → present**, set
by where daily bars begin — earlier filings cannot be priced against.

## 4. How work continues between sessions

**The machine accumulates evidence continuously. Humans interpret it in
sessions.**

Runs unattended: ingest, normalisation, feature computation, pre-registered
tests, paper trading, health reporting, and every halt/suspend/demote action.

Never unattended: parameter search, strategy generation, or anything that
selects a winner across variants.

Permanently human-gated: promotion past the compiled ceiling, widening any
risk limit, and deploying new or changed strategy logic.

The system makes progress while unattended. It never *decides* while
unattended.

**Growth is budgeted, not discovered.** Every quantity that can grow — table
sizes, rebuild durations, disk use — carries a declared limit with the
measurement that set it. Crossing one is reported as an expired assumption
rather than a failure, so the response is to re-measure while it is still cheap.

**And nothing is decided on an estimate.** Any number that will inform a
decision is checked against the real thing before it is used — the API, the
database, the actual response — and where that is impossible it is labelled
ASSUMED with what would settle it. This is invariant 21, and it exists because
six confident figures during design were each wrong when finally measured, by
factors up to 48×. It applies to anyone working on this, including a Claude
Desktop session reading this file: a plausible number is not a finding.

## 5. Milestones

| | Milestone | Gate |
|---|---|---|
| M1 | Ingest → raw store, running continuously | Data arriving daily, gaps visible |
| M2 | Normalise → features | Features reproducible from raw |
| **M3** | **Backtest a strategy** ← *first real decision point* | Survives cost and bias controls |
| M4 | Paper execution | Live tracks paper |
| M5–M6 | Capped live, then live | — |

**M1 and M2 are complete; M3 has run (§0) and its gate is not met: the effect
survives every cost model but appears in only one half of its window. M4 is
built, has traded once on paper (*corrected 2026-12-10; this said it had never
traded*), and proceeds for operational validation only.
M5–M6 are not started.** *The M3 gate status was stated 2026-11-21; before that
this section listed M3 as run without saying whether it passed.*

**Open before the first paper order:** a few dry-run nights. The ranged
catch-up, the nightly chain run by hand and the fractionability re-run are
done (2026-11-24). The panel is current to 2026-11-20 and the nightly timer is
on. Paper trading then starts only on an explicit owner decision. *Corrected 2026-11-21:*
the nightly chain had been described as bringing the feeds' ten-week gap
forward. It reaches back only days for prices, and would have left a two-month
hole that its own health gate did not look far enough back to see. Fixed the
same day: the nightly fetch now refuses, before fetching anything, when a feed
is further behind than it reaches. A storage budget being exceeded also no
longer stops the chain. That was always meant to be a warning, and it would
have halted every night. Paper trading
is then enabled by an explicit owner decision.

**Five of the ten open questions gated M3**, and they are one question wearing
different clothes: *which securities exist, which are eligible, and which can be
joined to a filing.* **They now carry dispositions, and the distinction matters:**
question 6 is **answered**; questions 4, 5, 8 and 10 are **moot rather than
resolved** — the thing they blocked is not being built, the defects are
unchanged, and none of them fails loudly. Anything re-pointing this instrument at
a new question inherits all four silently.

| # | Question | Why it blocks |
|---|---|---|
| 4 | Identity intervals begin at first *observation*, not first trade | A name trading from 2016 whose first dated evidence is 2020 has no identity for four tradeable years. Unmeasured |
| 5 | 3,401 priced symbols carry no identity evidence at all | Nothing to join *from*. The 13D/G edge reached none of them and structurally cannot — it fills a link that already half exists |
| **6** | **Universe selection beyond the screen — ANSWERED** | **Was the largest, at ~220 candidates per open slot. Inside the specified cap band the funnel is ~8:1, not 220:1, and selecting at random from the signal set is the best rule found; both ranking rules tested did worse than chance within the same pool** |
| 8 | What counts as common stock is undecided | Over twelve thousand distinct 13(f) class labels, because they embed rates and expiry dates. This decides which securities are *eligible at all*, and closed-end funds currently carry the same label as operating companies |
| 10 | The 13D/G subject company is unaudited | Described above. A wrong-but-well-formed edge trips no guard |

Questions 1–3 need real fills and cannot be settled before paper trading —
**except that question 3's cost half is now partly answered without them**: the
arms rank identically under both cost models, so the result is not
fill-dependent. Question 9 is **met**: the resolved trading mode is persisted with every order
and committed before the `POST` — the commit itself was found missing and fixed
on 2026-10-04, before any order existed.

*History from here to the end of this section, kept for its reasoning.*

**The first signal family was built next.** Activist stakes: every reporting
person's percent of class, read off the 13D/G cover page. Two things about it
are worth knowing because they generalise.

The documents were already held — but only *one per company*, which was exactly
right for the job they were fetched for (establishing which company a filing is
about) and useless for this one, which needs every stake as a dated event. 3.9%
of the relevant events were held. The re-fetch **completed** — 280,479 documents,
back to the start of the window.

And the extractor was sampled across five eras before a line of it was written.
That found the modern format has **two** schemas rather than one, where a parser
knowing only the first returns nothing for the commoner filing type *and still
looks healthy*, because the rarer type keeps parsing. Yield went 83% to 100% on
that plus one HTML-entity fix. Both discoveries came from sampling oldest,
newest and three between rather than checking one document — which is a written
rule here precisely because it has paid off repeatedly.

**The first backtest can now be run, and it has a stop attached.** Three
variants of the same strategy, identical but for which names they pick: one
selecting at random from the day's signals, one applying the candidate ranking
rule, and one selecting at random from the whole eligible universe while
ignoring signals entirely.

That third arm is the one that matters. Comparing ranking rules to each other
cannot distinguish "the ranking is useless" from "the signals carry nothing" —
and if selecting at random from signals is no better than selecting at random
from anything, there is nothing here to rank and no rule can rescue it.

**The stop is binding, and was agreed before any of it ran.** If that is the
result, the milestone ends rather than becoming "try a different signal set".
Recorded in advance because that is the only moment the answer is honest.

**Every run is logged whether it succeeds or not**, in an append-only table the
database itself refuses to let anyone edit. A finished run cannot be rewritten
and a hypothesis cannot be amended after seeing results. A strategy that beats
the market on the fortieth variant tried and on the first are different claims,
and only the count distinguishes them — so the count is not something anyone has
to remember to keep.

**Backtest before paper trading** is deliberate: paper requires building the
entire execution path, which is a large and dangerous surface to build before
knowing whether the signal works.

**M4's first prerequisite was the trading mode**, which was not recorded
anywhere. It is now persisted with every order, and committed before the order
is sent.

M1 backfills history rather than only collecting forward, phased so that
metadata — which unlocks three of the four signals — lands first, and running
newest-first so backfill depth is a consequence of available disk rather than a
decision defended up front.

## 6. Decisions made — do not re-litigate

134 decisions are recorded with full reasoning in `DECISIONS.md`
(private repo). Headlines: start fresh · small caps · filings-primary · daily
rebalance · 120 names (originally 40–60) · **no model in v1** · backtest-first · turnover as a
budgeted constraint · buffer zones on universe thresholds · terminal events
default to −100% · both price series retained · pre-registration · one live
strategy by policy, many by schema · demotion automatic, promotion human ·
raw store in Postgres with blobs behind an interface · backfill immediately,
phased and newest-first · historical universe reconstructed from EDGAR
full-index · window fixed at 2016-01-04 by bar history · raw payloads stored for
every feed with no exception · price the whole symbol union and filter later ·
the daily job reads an index rather than sweeping · derived tables are
disposable and rebuilt, raw never is · **capital ramps by raising the book size
for new opens, never by topping up held positions; position count stays 120**
(2026-11-21).

**Several conclusions reversed earlier ones during design.** They are recorded
as reversals because the reasoning matters — including that small caps are not
news-starved relative to large caps (only relative to mega-caps), that the
second news vendor does not dominate the first (it has no usable history), and
that forward data collection does *not* block backtesting at daily cadence.

**Two more reversals came from building rather than designing.** The 13(f)
PDFs were accepted on measurements of 54.5% recall and 98.3% agreement;
rebuilding the parser positionally reached 100% on both, so the earlier figures
described a technique rather than the document. And a check-digit pass rate
reported as "95–100%" turned out to be measuring a mixed population — real
securities pass at 100.0000%, while the SEC's constructed option identifiers
fail by design and are half the rows.

## 7. Out of scope for v1

Model extraction · fundamentals (restated → invisible lookahead) · YouTube
(value unmeasured) · social (manipulation surface) · second news vendor (no
backtest history) · intraday anything · multi-strategy capital allocation
(schema supports it, policy defers it) · options, macro, transcripts.

## 8. How this repo works

**This repo is public and contains documentation only.** The code lives in a
separate private repo. Strategy specifics, thresholds, and credentials never
appear here.

| File | Contents |
|---|---|
| **`BRIEF.md`** | This file — current state, read first |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Pipeline, components, the 22 invariants |

Four further documents live in the **private code repo**: `FEEDS.md` (measured
API behaviour), `DECISIONS.md` (dated log with full reasoning),
`RESEARCH.md` (literature with design implications), and `RAMP.md` (the capital
ramp proposal, kept as drafted, with its disposition and corrections at the
top). Their conclusions are
summarised above, so you do not need them to be current — ask for a paste if
you want the underlying detail.

**Reading order for a cold start:** this file, then `ARCHITECTURE.md`. That is
the whole public set and it is enough to be current.

**On trusting these documents.** Everything marked MEASURED was verified
against a live API on a stated date. Everything marked ASSUMED was not. That
distinction is load-bearing: the previous build produced an analysis resting on
figures that turned out never to have existed. If a number here has no marker
and no source, treat it as unverified and say so.
