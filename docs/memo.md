
# Memo: Checking A/B tests too early leads to wrong calls

**To:** Product and experimentation teams
**From:** Joey Lee
**Re:** What happens when teams stop tests at the first good-looking result

## The problem

Teams often watch A/B test results daily and stop as soon as the new version looks like a winner or a loser. Because results bounce around by chance from day to day, stopping at the first good-looking moment often catches a lucky swing rather than a real effect.

## What I did

I used real records from 78 website tests run by ASOS, an online fashion retailer, with results recorded twice a day while each test ran. I replayed each test as if a team had checked it at every update and stopped at the first "significant" result, and compared that with what the team would have concluded by waiting until the end. To keep the analysis honest, I made every decision on half the tests and reported results only from the other half.

## What I found

- **A third of early calls disagreed with the final result.** In 34% of cases, stopping early led to a different decision than waiting.
- **Early "winners" often weren't.** Only about half of the changes declared winners early were still winners at the end.
- **Early results were inflated.** When tests stopped early, the measured improvement was typically about 2.3× larger than at the end. A real +1% gain would look like +2.3%, which leads to forecasts that don't come true.

## What to do instead

Teams don't have to stop checking daily. They need a method built for it. A **sequential test** asks for stronger evidence early on, when results are most volatile, and relaxes as data comes in.

On the same tests, a sequential test:

- **cut wrong early calls by about two-thirds** (70 → 23)
- **made early winners more reliable** (53% → 71% held up)
- **typically took just 1.5 extra days** to reach a decision

The trade-off: it's more cautious, so it missed a few real effects that a single end-of-test check would have caught.

## Recommendation

If your team monitors tests continuously, switch to a sequential testing method. Most experimentation platforms support one. If you can't, decide the test length in advance and judge the result only at the end.

*Caveats: results come from 78 tests at one company. They aren't a judgment of ASOS's business, and the end-of-test result is the best available reference, not a guaranteed truth. Full analysis: github.com/jolee1139/asos-peeking*
