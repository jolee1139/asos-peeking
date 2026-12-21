
# The Cost of Checking Too Early: Replaying 78 Real Website Tests from ASOS

*Project scope · Joey Lee*

## Summary

Companies test changes to their websites on real customers all the time. They have to wait until a test is finished before looking at the results. But many teams check every day and stop the instant the new version looks like it's winning. Statisticians have shown with computer simulations that ending the test prematurely leads teams to trust changes that don't really work and to overestimate the ones that do. How much this matters at a real company is less known.

ASOS is a large online fashion retailer. It published twice-daily records of 78 real website tests. This project recreates each test as if a team were checking it at every update, and measures how often that team would have reached a different decision, and how much it would have exaggerated the results, compared with waiting until the end.

## 1. Background

### The company

ASOS is a British fashion retailer that operates only online, through its website and app. Because the website *is* the store, small changes to it, such as a different layout, better product recommendations, or a simpler checkout, can noticeably change how much customers buy.

### How companies test website changes

To find out whether a change helps, ASOS runs a test. Each visitor is randomly shown either the current website or the new version. Since the split is random, the two groups are alike in every other way, so if the new-version group buys more, the change is the likely reason. This is called an **A/B test**.

### The rule: wait, then check once

Even when a change does nothing, the two groups never buy at exactly the same rate. Day to day, the numbers bounce around by luck. Statisticians have a standard check for whether a difference is bigger than luck would usually produce. It's set up so that a change that does nothing gets wrongly declared a winner only about 5% of the time.

That 5% promise holds only if the team decides in advance how long the test will run, waits until the end, and **checks once**.

### What teams actually do

In practice, results update live on a dashboard and teams are pressed to move fast. So they check every day, and the first day the new version looks like a winner, they stop the test and roll it out. This is called **peeking**.

### Why that's a problem

Because day-to-day numbers bounce around by luck, checking every day and stopping the first time you're ahead means you'll often catch a lucky high point instead of a real improvement. It's like flipping a coin and stopping the first time heads is ahead. If you do it often enough, you'll almost always be ahead at some point, even with a fair coin.

Two things go wrong:

1. **Teams roll out changes that don't actually work.** The 5% error rate can climb several times higher.
2. **Teams overestimate the changes that do work.** Stopping at a high point means the measured improvement is bigger than the real one. A change that truly lifts sales by 1% might be reported as 3%, and budgets and forecasts get built around gains that never arrive.

There are methods that let teams check every day safely. They ask for much stronger evidence early on, when the numbers are bounciest, and relax as more data comes in.

### What's missing

Researchers have shown the problem mostly with computer simulations, where the right answer is known in advance. Less is known about how much it matters at a real company, with real customers, real traffic, and real day-to-day swings. To study that, we need records of how real tests looked **while they were running**, and companies almost never publish those.

## 2. The data

In 2021, ASOS and researchers at Imperial College London released exactly that kind of record (Liu et al., 2021).

|                   |                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------- |
| Tests             | 78 real website tests, run in 2019–2020                                           |
| Changes tested    | 99. Some tests compared several new versions against the current site.             |
| Business measures | 4 per test. ASOS didn't say exactly which, for confidentiality.                    |
| Snapshots         | Each test's results recorded twice a day while it was running, not just at the end |

The snapshots are what make this possible. For each test, we can see what a team checking it at every update would have seen, and what they would have decided.

## 3. The question

> If ASOS's teams had checked each test at every snapshot and stopped the moment it looked like a winner, how often would they have reached a different decision than by waiting until the end, and how much would they have exaggerated the size of the improvement?

**What gets measured:**

1. **How often the decision changes.** For each test and business measure, compare the "checked at every snapshot" decision with the "waited until the end" decision, and count how often they disagree.
2. **How much early stopping exaggerates.** For tests that would have stopped early, compare the improvement measured at the stopping point with the improvement measured at the end.
3. **How much the safe method helps.** Repeat the replay using one method built for continuous checking, and compare the results.

*For technical readers:* at each checkpoint, apply a two-sample z-test at α = 0.05 and stop at the first significant result. Compare that decision and effect estimate with a single test at the final checkpoint. Repeat with one sequential testing method, chosen during exploratory analysis.

## 4. Plan

1. **Get to know the data.** Understand what each row means, how the snapshots work, and how tests, versions, and measures are recorded.
2. **Set half the tests aside.** Before looking at any results, randomly split the 78 tests into two halves. One half is for exploring. The other stays untouched.
3. **Explore using the first half only.** Build the snapshot-by-snapshot replay and make every analysis decision: which measures to use, which safe method to compare against, and what to exclude.
4. **Lock the plan.** Write down every decision and save it with a timestamp before opening the second half.
5. **Run the locked plan once on the second half.** That's the result that gets reported.
6. **Write it up.** Notebooks with the full analysis, plus a one-page summary for non-technical readers.

Steps 2–5 guard against a common trap: trying many analyses and only reporting the one that gives an interesting answer. The result will be reported whatever it shows. "Checking early rarely changed ASOS's decisions" is just as valid a finding as "it often did."

## 5. What this can and can't tell us

- **We'll never know the true answer for any test.** Nobody knows for sure whether ASOS's changes really worked. The end-of-test result is the best evidence available, so it's what the early-check decision gets compared against. Findings will be worded as "disagreed with the final result," not "was wrong."
- **We don't know how ASOS decided when to end each test.** Its internal rule wasn't published. If it tended to end tests when results looked convincing, even the final results may lean a little optimistic.
- **Early days can differ for reasons besides luck.** The first few days cover fewer days of the week, and regular customers may react strongly to anything new before settling down. These will be noted but not separately measured.
- **78 tests isn't many,** and only half are used for the final result. Findings will come with honest ranges of uncertainty.
- **These results don't represent ASOS's business as a whole,** as the dataset authors note.

## 6. Deliverables

- Analysis notebooks: getting to know the data, exploration, final run
- The locked analysis plan, saved before the final run
- A one-page summary for product and business readers

## 7. Not part of this project

Interesting, but beyond the one-week scope:

- Adjusting every test's result to correct for luck across the whole collection
- Checking whether each test had enough visitors to detect realistic improvements
- How often the 4 business measures disagreed within the same test
- Separating "customers reacting to something new" from plain luck
- Developing new testing methods

## References

- Liu, C. H. B., Cardoso, Â., Couturier, P., & McCoy, E. J. (2021). Datasets for online controlled experiments. *NeurIPS Datasets and Benchmarks Track*. https://arxiv.org/abs/2111.10198
- Johari, R., Koomen, P., Pekelis, L., & Walsh, D. (2017). Peeking at A/B tests: Why it matters, and what to do about it. *KDD*.
- Gelman, A., & Carlin, J. (2014). Beyond power calculations: Assessing Type S (sign) and Type M (magnitude) errors. *Perspectives on Psychological Science*.
