# Bayesian Study Planner

## COSC 329 Project Report

Sultan Aldeiro and John Kwon

November 12, 2026 (revised November 22, November 28 and December 9, 2026)

Code and data: https://github.com/AldeiroSultan/COSC329-Project

Presentation video (4:13): <https://youtu.be/BSUHpC3nRU4>

## 1. Project aim

Our aim was to build something that helps a student decide what kind of studying makes sense for today. Having an exam coming up does not tell you much on its own. You might need a long study block, a short review, or just a rest day, and that depends on how well you actually know the material and how stressed you are.

We built a Bayesian Study Planner. It takes difficulty, practice quiz results, sleep and the number of days before the exam as evidence. The network uses that to estimate how well the student has mastered three concepts, how stressed they are and how likely they are to pass. Then the decision part compares four actions using expected utility and picks the best one. The chosen action can be written to Google Calendar or exported as an `.ics` file.

For example, a student who finds every concept hard and got low quiz results two days before the exam gets a five-hour study block. A student who already knows the material and has two weeks left gets a rest day. Both of them go through the same model, and the only thing that changes is the evidence.

We also built a web dashboard, so you can change the evidence and see the probabilities, the action scores and the proposed session all in one place. One thing to keep in mind is that all of our data is simulated. The results show how the system works, but they say nothing about how accurately it would predict a real student's exam result.

### Plan versus what we built

Our 2-week plan (`docs/PLAN.md`) split the work into main features (MF) and tasks (TI). Everything in it is finished.

| Plan item | What it is | Status | Where in this report |
|---|---|---|---|
| MF-00001 | Bayesian network with hand-crafted CPTs | Done | Section 2 |
| MF-00002 | Simulated data, 5,000 students | Done | Section 3 |
| MF-00003 | Learning the CPTs with Laplace smoothing | Done | Section 4 |
| MF-00004 | Inference and expected-utility decisions | Done | Sections 5 and 6 |
| MF-00005 | Google Calendar and `.ics` integration | Done | Section 7 |
| MF-00006 | Student scenarios and the 14-day demo | Done | Section 8 |
| MF-00007 | Web dashboard | Done | Section 7 |
| TI-00001 to TI-00005 | CI and environment, tests, Google setup, figures, this report | Done | Section 8 and the repository |

We added two things after the plan was written. The first is the sensitivity analysis (TI-00006), which we use in the discussion in Section 9. The second is a redesign of the dashboard with a guided tour (MF-00008). The README lists every feature with the files that implement it and the number of tests for each one.

## 2. Network structure and initial probabilities

![Figure 1. Bayesian network used by the study planner.](figures/network.png)

The network has 13 discrete nodes and 12 directed edges. Nine of the nodes describe difficulty, mastery, days left, stress and exam success. The other four are the three practice quizzes and sleep. We included those four because a student cannot measure their own mastery or stress as a probability, but they can tell us what they got on a quiz or how they slept.

| Variable | States | Parents |
|---|---|---|
| Difficulty_C1, C2, C3 | easy, medium, hard | None |
| Mastery_C1, C2, C3 | low, high | Corresponding difficulty |
| Quiz_C1, C2, C3 | low, high | Corresponding mastery |
| DaysLeft | few, some, many | None |
| Stress | low, high | DaysLeft |
| Sleep | poor, good | Stress |
| ExamSuccess | fail, pass | All three mastery nodes and Stress |

DaysLeft is split into few (0-3 days), some (4-10 days) and many (more than 10 days). Difficulty and days left are required. Quiz results and sleep are optional, and if the student does not give them we leave those nodes unobserved instead of assuming the quiz was low or the sleep was poor.

The direction of each edge is an assumption we made. Difficulty affects mastery, and mastery affects how the student does on a quiz. This means a quiz still gives us evidence about mastery even though the arrow points from mastery to the quiz. Days left affects stress, stress affects sleep, and finally mastery and stress both affect exam success. These are modeling choices for this project, not causal relationships we got from real student data.

### Initial conditional probability tables

The hand-crafted model is our starting point, and later we compare it with the learned probabilities. A conditional probability table (CPT) lists the probability of each state of a variable for every combination of its parents.

| Probability | Hand-crafted values |
|---|---|
| Difficulty: easy, medium, hard | 0.30, 0.40, 0.30 |
| DaysLeft: few, some, many | 0.20, 0.40, 0.40 |
| High mastery given easy, medium, hard | 0.80, 0.55, 0.25 |
| High quiz result given low, high mastery | 0.20, 0.85 |
| High stress given few, some, many days | 0.80, 0.45, 0.20 |
| Poor sleep given low, high stress | 0.25, 0.65 |

For example, easy material starts with an 80% chance of high mastery, compared with 25% for hard material. Quizzes are not perfect either: a student with low mastery still has a 20% chance of getting a high quiz result. This lets the network use quiz evidence without pretending that one quiz tells us everything.

Exam success depends on how many concepts are mastered and on whether stress is high. At the start the model treats all three concepts as equally important.

| Concepts mastered | P(pass), low stress | P(pass), high stress |
|---|---|---|
| 0 | 0.10 | 0.05 |
| 1 | 0.35 | 0.25 |
| 2 | 0.70 | 0.55 |
| 3 | 0.95 | 0.85 |

The real ExamSuccess CPT has 16 parent configurations (eight mastery combinations, each with two stress states). The table above groups the combinations that have the same number of mastered concepts, just to keep it short. The learned CPT later estimates each of the 16 separately.

## 3. Data and simulation

We used simulated data because the model needs difficulty, mastery, quizzes, stress, sleep and the exam result recorded together, and we do not have a real dataset like that. Simulating also lets us check the learning step against a process we know. It does not tell us that our assumptions match real students.

The dataset has 5,000 student records generated with random seed 329. Each row has a student ID, the 13 network variables and the raw number of days before the exam. The state names are the same as the ones in the network.

The generator follows the rules below, where sigmoid(z) = 1 / (1 + exp(-z)), d is the difficulty coded as 0, 1 or 2, and k is the number of mastered concepts.

| Variable | Generation rule |
|---|---|
| Difficulty | easy 0.30, medium 0.40, hard 0.30 |
| High mastery | Bernoulli(sigmoid(1.4 - 1.3d)) |
| High quiz result | Probability 0.85 if mastered, otherwise 0.20; add normal probability noise with standard deviation 0.03 and clip to a valid range |
| Days before exam | Uniform integer from 1 to 21 |
| High stress | Bernoulli(sigmoid(1.6 - 0.18days)) |
| Poor sleep | Probability 0.65 with high stress, otherwise 0.25 |
| Passing | Bernoulli(sigmoid(-2.2 + 1.6k - 0.6[high stress])) |

With these rules, harder concepts are less likely to be mastered and stress is more likely when the exam is close. They are close to our hand-crafted probabilities but they do not copy every table exactly, so the learning step has some differences to find.

There are 36 free parameters across the nine learned CPTs: nine for mastery, six for quizzes, three for stress, two for sleep and 16 for exam success. With 5,000 records that works out to about 139 rows per parameter. An average like that does not tell us whether the rare combinations have enough data, so we also checked the count for each parent configuration. The smallest count is 236 records (for one ExamSuccess parent configuration), and every learned parent configuration shows up in the data.

## 4. Learning the CPTs

The learning step is the training part of this project. There is no neural network or iterative optimizer here. We just count, so there are no training epochs to report.

We learn the CPTs for Mastery_C1 to C3, Quiz_C1 to C3, Stress, Sleep and ExamSuccess. The four root priors (the three difficulties and days left) stay hand-crafted, because difficulty and days left are given to us as evidence when the planner makes a decision.

For each variable the code counts how many records have each state for each parent configuration. We use Laplace smoothing with alpha = 1:

```text
P(X = x | parents = u) = (N(x, u) + 1) / (N(u) + number of X states)
```

This adds one count to every possible state. Without it, an outcome that never showed up would get a probability of zero, and with it a parent configuration that never appears just gets a uniform distribution. For example, if 650 out of 1,000 stressed students slept poorly, the smoothed estimate would be 651 / 1002 = 0.6497. That is only an illustration of the calculation and not a count from our dataset.

![Figure 2. Hand-crafted and learned probabilities for all nine learned CPTs.](figures/cpt_comparison.png)

| Probability | Hand-crafted | Learned, rounded |
|---|---|---|
| High mastery for C1: easy / medium / hard | .80 / .55 / .25 | .79 / .53 / .24 |
| High quiz C1: low / high mastery | .20 / .85 | .20 / .85 |
| High stress: few / some / many days | .80 / .45 / .20 | .78 / .57 / .24 |
| Good sleep: low / high stress | .75 / .35 | .76 / .35 |
| Pass: all concepts mastered, low / high stress | .95 / .85 | .94 / .85 |

Across all 72 probability cells, the mean absolute difference is 0.020 and the largest is 0.120. The biggest difference is stress when there are 4-10 days left: we guessed 0.45 and the learned value is about 0.57. That comes from how the simulation's stress curve behaves inside that bucket (we explain it in Section 9). So learning is recovering the pattern in the simulated data, not just handing our original table back.

We also compared every learned CPT with pgmpy's K2 estimator, which uses add-one smoothing too. The largest difference is zero up to floating-point precision. That tells us our counting code agrees with the library, but it does not tell us the probabilities are accurate for real students.

## 5. Inference

The inference task is to estimate each concept's mastery, the chance of high stress and the chance of passing once the evidence is entered. We use exact variable elimination from pgmpy.

For example, in the hand-crafted model an easy concept starts with P(high mastery) = 0.80. If the student then gets a high quiz result, Bayes' rule gives:

```text
P(high mastery | easy, high quiz)
  = (0.80 x 0.85) / ((0.80 x 0.85) + (0.20 x 0.20))
  = 0.944
```

So the quiz moves the estimate from 80% up to about 94%, and a low quiz moves it the other way. Poor sleep does the same kind of thing for stress. This is why the optional observations matter: two students with the same difficulty ratings and exam date can still get different estimates.

The pass probability shown on the dashboard is the model's estimate before today's action. It is a separate number from the expected utility that we use to pick the action.

## 6. Actions and expected utility

The planner compares four actions. Each one has a study time, an assumed mastery boost and an assumed stress change.

| Action | Hours | Mastery boost | Stress change |
|---|---|---|---|
| Intense block | 5 | 0.35, all concepts | +0.20 |
| Focused session | 2.5 | 0.50, weakest concept | +0.03 |
| Light review | 1 | 0.20, all concepts | -0.04 |
| Rest day | 0 | 0 | -0.08 |

The mastery boost closes part of the remaining gap to full mastery, and in the decision calculation we multiply it by an urgency factor: 1.0 for few days, 0.7 for some days and 0.3 for many days.

```text
Updated mastery probability = p + boost x urgency x (1 - p)
Updated stress probability = clip(p_stress + stress_change, 0, 1)
```

The focused session only updates the concept with the lowest estimated mastery, and if two concepts tie we take the first one in the configured order. The boosts and urgency factors are numbers we chose. They were not learned from real study-session outcomes.

The utility table gives a score to passing or failing under low or high stress, and we subtract one point for every hour of studying.

| Outcome | Low stress | High stress |
|---|---|---|
| Pass | 100 | 85 |
| Fail | 10 | 0 |

So the model values passing, but it also cares about stress and about the time spent. For each action we go through the eight mastery combinations and the two stress states, weight the utility of passing and failing by the ExamSuccess CPT and the adjusted probabilities, and subtract the time cost. The action with the highest expected utility wins.

This calculation multiplies the adjusted mastery marginals and the stress marginal together. With our current network and evidence the separate branches are independent before the action, so that works, but the action effects are still a simplified construction and not a joint model learned from data. If we added shared causes or more evidence to the network, we would have to check that independence assumption again.

For the struggling student, the learned-model utilities are 23.4 for intense, 15.9 for focused, 22.0 for light and 11.2 for rest. Intense wins because the assumed benefit across all three weak concepts is bigger than its stress and time costs. It only beats light review by about 1.4 points though, so we would not call it an obvious choice in the real world.

## 7. Calendar and dashboard

The calendar code supports Google Calendar, local `.ics` files and an in-memory calendar that we use for tests and the dashboard preview. To find an exam it looks for event titles that contain exam, midterm or final, and then works out the days left from that date. The CLI demos skip this and give the scenario's exam date directly, and the dashboard uses the date typed into the form.

When we plan a day, the earlier planner sessions for that day are removed before the new one is created, and a rest decision creates no session at all. That way we can run the planner again without stacking up duplicate study blocks. We only ever delete events whose title starts with `[BayesPlanner]`, and the backend refuses to delete anything else.

The scheduler looks for the earliest free start time in 30-minute steps from 10:00, and the session has to end by 22:00. If the day is full it falls back to 10:00, which can overlap an existing event, so that is a limitation. The event description includes the exam, the probabilities, the action utilities and the weakest concept when it matters, so you can see why the planner chose that session just from the calendar event.

The dashboard uses the same inference and decision code. It has five student profiles, custom inputs, a selector for the learned or hand-crafted model, belief bars, an action-score chart and table, and an inspector for the network and its CPTs. The seven-day calendar only shows today's preview and the other days are empty. Each request gets a fresh in-memory calendar, and the dashboard never writes to Google Calendar.

We wanted someone who has never seen the model to be able to use it. The dashboard has a light theme (warm ivory with forest green) and a dark theme (deep green), all the text is set in Lexend Deca (a clean geometric sans-serif), and the controls are raised and pressed-in surfaces (a neumorphic style). A short tour highlights each control the first time you open it, and the **?** button replays it. The **?** button also has three guided examples (struggling student, well-prepared student, one weak concept). A guided example fills in the evidence, presses Calculate, explains each result as it shows up and ends with a summary card: the recommendation as a headline, two short labelled paragraphs that say what the scores mean and flag a close call, and the numbers as graphics (pass-chance and stress gauges, the study time and the four action scores as bars). The explanations are generated from the model's actual output and are not written in advance. Design notes are in `docs/DASHBOARD.md`.

### Live calendar check

On November 12, 2026, Sultan completed the OAuth flow and ran the struggling scenario against Google Calendar. It created a `[BayesPlanner]` five-hour block from 10:00 to 15:00. The event showed a 9% pass estimate, a 78% high-stress estimate and the four utility values described above. Those numbers belong to the simulated scenario, not to Sultan's own exams.

![Figure 3. Google Calendar event created during the live struggling-scenario test. Screenshot supplied by Sultan.](figures/google_calendar_live.png)

After running the advanced scenario, Sultan confirmed the study block was gone. So we checked live sign-in, event creation and the rest-day cleanup. The screenshot shows the created event, and we confirmed the removal by hand instead of taking a second screenshot.

## 8. Results and testing

### Different students, different actions

![Figure 4. Expected utility of the four actions for each simulated student.](figures/expected_utility.png)

| Student | Evidence summary | Chosen action | Best EU | Runner-up EU |
|---|---|---|---|---|
| Struggling | Hard concepts, low quizzes, 2 days left | Intense, 5 h | 23.4 | Light, 22.0 |
| Advanced | Easy concepts, high quizzes, 14 days left | Rest | 87.2 | Light, 85.5 |
| One weak spot | C3 hard with low quiz, 7 days left | Focused, 2.5 h | 54.1 | Light, 53.8 |
| Average, early | Medium concepts, good sleep, 18 days left | Light, 1 h | 59.2 | Rest, 58.7 |
| Burnt-out | Medium concepts, high quizzes, poor sleep, 3 days left | Light, 1 h | 64.4 | Rest, 63.9 |

All four actions show up across the five students. The one-weak-spot case is a good example: its mastery estimates are about 79%, 79% and 5%, so under this model a focused session on C3 makes more sense than spending the same effort on all three concepts. For the burnt-out student the high quiz results already point to mastery, while poor sleep pushes the stress estimate up to about 91%, so the model picks a light review over a longer session.

The chosen actions are the same under the learned and the hand-crafted models for all five profiles, but a few of the margins are small. For the one-weak-spot student, focused beats light by only about 0.3 utility points. We think that is a good reason to show the full comparison instead of presenting the recommendation as certain, and it is also why we ran the sensitivity test in Section 9.

### Two-week simulation

The longer demo runs the planner once a day for 14 days. Both students start with an exam 14 days away, so the struggling student starts from a different date than in the two-day scenario above. After each study session the simulated true mastery goes up by the action's boost (in the simulated student the boost is not scaled by urgency), and a practice quiz turns high once true mastery reaches 0.5.

| Result | Struggling student | Advanced student |
|---|---|---|
| Daily actions | Light review throughout | Rest throughout |
| Total study time | 14 hours | 0 hours |
| Quizzes | Low on days 1-3, high from day 4 | High throughout |
| Chosen-action EU | 21.6 initially; 59.3 on day 4; 51.8 on day 14 | 87.2 initially; 74.8 on day 14 |
| Baseline P(pass) | 12% initially; 56% on day 4; 50% on day 14 | 87% initially; 82% on day 14 |

The struggling student improves in the simulation because the light study starts early and the quiz evidence changes later. The pass estimate still drops slightly as the exam gets closer because stress goes up. So this shows how evidence and time interact in the model, but it does not prove that an hour a day would work this way for a real student, because the simulated improvement follows the same kind of boost assumptions the planner uses.

### Testing

**Result.** All **179 tests pass** (`python -m pytest -q`). The same command runs automatically on every pull request and push through the `Tests` GitHub Actions workflow, which installs `requirements.txt` on a clean Ubuntu machine with Python 3.14 (https://github.com/AldeiroSultan/COSC329-Project/actions). The workflow was green on both `main` and `staging` when we wrote this.

**Testing criteria.** A test passes when:

1. *Exact checks* hold: the probability tables are valid (every CPT column sums to 1 and no learned probability is exactly 0), our Laplace estimates equal pgmpy's K2 estimator (largest difference below 1e-9, and we observe 0), and the expected utilities match a hand calculation (for example 22.4 for intense and 21.8 for light for the struggling student in the hand-crafted model).
2. *Statistical checks* hold within a stated tolerance: the simulated frequencies and the learned probabilities are within 0.03 to 0.05 of the probabilities in the generating functions.
3. *Behavior checks* hold: the five demo students choose their expected actions under both the learned and the hand-crafted model, at least three different actions appear, and the plan changes as the exam gets closer.
4. *Safety and reproducibility checks* hold: the planner never deletes an event it did not create, a fixed seed gives an identical CSV, and the committed learned-CPT file matches the committed CSV.

**Test cases.**

| Test file | Tests | What it checks |
|---|---|---|
| `test_network.py` | 5 | 13 nodes; model passes pgmpy's validity check; every CPT column sums to 1; ExamSuccess, Mastery and Sleep values match the hand-crafted tables |
| `test_simulate.py` | 10 | Fixed seed reproduces the data; columns and state names; DaysLeft buckets; frequencies near the generating functions; pass rate rises with mastery and falls with stress; every parent configuration has more than 10 rows; committed CSV matches the documented schema and seed |
| `test_learning.py` | 24 | Laplace formula on a worked example; unseen parent configuration gives a uniform column; alpha = 0 gives maximum likelihood; unknown states rejected; nine CPTs learned; agreement with pgmpy K2 for each of the nine; learned model valid; learned vs hand-crafted tolerance on all 72 cells; sparse ExamSuccess table; committed JSON matches committed CSV |
| `test_inference.py` | 9 | Evidence conversion; difficulty-only posterior equals the CPT; Bayes-rule value 0.944; low quiz lowers and high quiz raises mastery; poor sleep raises stress; fewer days raise stress and lower the pass chance |
| `test_decision.py` | 29 | Effect of each action (rest changes only stress, intense boosts all concepts scaled by urgency, focused targets the weakest concept, stress clipped to [0, 1]); expected utility by hand; time cost per hour; argmax; five students on two models; at least three distinct actions; struggling student studies more than the advanced one; pushed harder as the exam nears |
| `test_calendar.py` | 12 | In-memory overlap and sorting; only `[BayesPlanner]` events cleared or deleted; exam detection; `.ics` save and load including all-day and UTC events; Google client request bodies, time zone, paging and delete guard (fake service); missing credentials message |
| `test_planner.py` | 13 | Five-hour block for the struggling student; days left taken from the calendar; rest day clears only planner sessions; re-running replaces instead of stacking; free-slot search and the full-day fallback; past exam rejected; several exams; `.ics` export |
| `test_scenarios.py` | 16 | Five students; 14-day run counts down, is deterministic and changes the plan; mastery rises and quizzes flip; calendar contents; demo output and command-line options |
| `test_sensitivity.py` | 8 | Baseline decisions; configuration restored after a run, even after an error; a huge time cost gives only rest days; weaker study benefit never makes a plan heavier; the advanced student is robust |
| `test_api.py` | 25 | Dashboard API: five students on both models with action and event duration; nine kinds of invalid input rejected; exam today and unknown observations; requests isolated from each other; network tables complete and normalized; missing data gives a clear error; credentials are never served |
| `test_viz.py` | 1 | The `figures` command writes three valid images |
| `test_dashboard_assets.py` | 27 | Front-end static checks: pages and scripts are served; every element, tour target and icon the script uses exists; no emoji; both themes meet WCAG AA text contrast and define the same colors; theme is applied before first paint; the three guided examples match real scenarios and their expected actions |

**Data used.** `data/processed/students.csv` (5,000 simulated students, seed 329; https://github.com/AldeiroSultan/COSC329-Project/blob/main/data/processed/students.csv) and `data/processed/learned_cpts.json` are committed in the repository. The five test students and their expected actions are defined in `study_planner/scenarios.py`. The smaller tables, the hand-written `.ics` text and the fake Google service are all built inside the tests, so no test needs a network connection or a Google account.

**What the tests do not cover.** They do not measure prediction accuracy on real students, because we have no real data. They also do not run the dashboard's JavaScript in a browser. The API behind it and the static checks above are tested, but the tour, both themes and the phone layout were only checked by hand in a browser. The live Google Calendar flow was checked by hand on November 12 (Section 7) and not automatically. So the tests show that the implementation is consistent and behaves the way we designed it, not that its recommendations are right for a real student.

## 9. Discussion, limitations and possible improvements

### Were the results expected?

Mostly yes. The learned probabilities are close to our hand-crafted ones (mean absolute difference 0.020 over 72 cells) and they match pgmpy's K2 estimator exactly. We expected that, because we generated the data from functions designed to sit near the hand-crafted values, and with at least 236 rows in every parent configuration, add-one smoothing moves an estimate by less than half a percentage point (by (1 - 2p) / (N + 2), at most 1/238). The five students also got the actions we would have guessed from their evidence: study hard when little is mastered and the exam is close, rest when well prepared, focus on the one weak concept, and go easy when stress is high. The choices are the same under the hand-crafted and the learned model. That agreement shows the code is consistent, but it does not show the recommendations are right for real students.

### What was unusual?

**Stress with 4-10 days left moved from .45 to .57.** Our hand-crafted .45 is the value of the generating curve at 10 days, which is the far end of that bucket, so it understated the bucket as a whole. Averaged over days 4 to 10 the curve is about .58 and the data gave .57 (for the other two buckets the curve averages .775 and .23, and the learned values are .78 and .24). So this is a bucketing effect: the CPT for a bucketed variable depends on how the real values are spread inside the bucket, and the learned number would change if real students' days-until-exam were spread differently.

**The struggling student with two weeks left is not told to cram.** The planner schedules one hour a day, the simulated quizzes turn from low to high on day 4, and the expected utility jumps from 21.6 to 59.3. This looked wrong to us at first. With 14 days left the urgency factor is only 0.3, so a five-hour block earns very little credit and still costs five hours, while the simulated student closes 20% of the remaining gap with each light session. So the behavior is the trade we intended (a little effort now for less cramming stress later), but it comes from learning assumptions that we set ourselves.

**The advanced student's pass estimate falls from 87% to 82% over two weeks** even though nothing changes in their mastery. Fewer days left raises stress, and stress lowers the chance of passing.

### Interpreting the results with course ideas

* **Conditional independence.** A quiz on concept 1 does not change our belief about concept 2 (we check this in `test_inference.py`). The only path between the two mastery nodes goes through ExamSuccess, which is a collider, and while the exam outcome is unobserved that path is blocked (d-separation). If the outcome were observed, like it is in the learning data, the concepts would become dependent ("explaining away"). We never observe it when we make a decision.
* **Diagnostic reasoning.** Quizzes and sleep are effects of mastery and stress, but they are the evidence we have about those causes. Bayes' rule turns them around: a high quiz on an easy concept lifts mastery from .80 to .944.
* **Maximum expected utility.** The decision only depends on the ordering of the four expected utilities. The top two are 0.3 to 1.7 points apart on a 0-100 scale, so picking the runner-up would cost very little under the model. That same closeness is what makes the choice sensitive, as the next experiment shows.
* **Smoothing.** Laplace smoothing trades a little bias (estimates get pulled toward uniform) for protection against zero probabilities. With thousands of rows the bias is tiny, but with sparse real data it would matter.

### How much do the decisions depend on our assumptions?

The action effects, the urgency factors and the utilities are all hand-set, so we changed them one at a time by roughly 25% and counted how many of the five students' decisions changed (`python -m study_planner.cli sensitivity`, learned model).

| Assumption (baseline) | Setting | Decisions that change |
|---|---|---|
| Cost per study hour (1.0) | 0.5 | none |
| | 2.0 | 4 of 5: struggling and one-weak-spot become light; average-early and burnt-out become rest |
| Utility of passing under high stress (85) | 70 | 3 of 5: struggling and one-weak-spot become light; burnt-out becomes rest |
| | 95 | none |
| Stress added by an intense block (+0.20) | +0.10 or +0.30 | none |
| All mastery boosts | x0.75 | 4 of 5, as for a time cost of 2.0 |
| | x1.25 | none |
| Urgency factors (1.0 / 0.7 / 0.3) | x0.75 | 4 of 5, as for a time cost of 2.0 |
| | x1.25 | none |

The decisions changed in 4 of the 10 settings (15 of 50 student decisions). Three things stand out. Firstly, every change goes to a *lighter* action and none goes to a heavier one, so the planner is already studying as much as the assumptions justify. Secondly, the advanced student's rest day never changes, which means strong evidence gives a robust decision, while the close calls (one weak spot and burnt-out) are the fragile ones. Thirdly, the stress added by an intense block did not matter at all within +/-0.10, so it is not worth spending more time tuning that number. The hand-crafted model gives the same pattern (16 of 50 decisions).

### Limitations

The biggest limitation is the data. We generated it from assumptions that sit close to our starting CPTs, so it is no surprise that the learned and hand-crafted values agree. The model has never been tested against real quiz histories or real exam results.

The action effects are the next weak point. We set the mastery boosts, the stress changes, the urgency factors and the utility scores ourselves, and learning the CPTs does not tell us how much a five-hour study block really helps. Since some of the utility margins are small, changing these assumptions can change the recommendation, which is what the sensitivity experiment above shows.

The network also simplifies the student quite a lot. It has only three equally weighted concepts, mastery and stress are just high or low, and the model has no memory of past sessions. In the two-week simulation, improvement only gets into the network through new quiz results, and fatigue and stress do not build up from one day to the next.

The calendar part treats each exam separately, so it does not balance a whole workload across several courses, and it falls back to 10:00 when the day is full. The dashboard only previews today, and its learned model is cached until the server restarts after the data changes.

There is one more limit with the learning that we should say plainly. Our CSV records each student's true mastery, so counting is enough to learn the CPTs. Real data would only have quizzes, sleep and exam results, which makes mastery a hidden variable. Then we could not find the CPTs by counting, and we would need expectation-maximization (EM), which alternates between inference over the hidden mastery (the variable elimination we already have) and re-estimating the tables. So our learning step is easier than the real problem.

### Challenges we ran into

Firstly, pgmpy renamed its `BayesianNetwork` class to `DiscreteBayesianNetwork` in newer versions, so `network.py` tries the new name first and falls back to the old one. Secondly, we could not use a real Google account in the automated tests, so we wrote a fake Google service for them, and the real flow was only checked by hand. While the Google OAuth app is in Testing mode, the sign-in also expires after about 7 days, which means deleting `token.json` and signing in again. Thirdly, after the dashboard redesign the browser kept using old cached CSS and JavaScript with the new page, and the layout looked broken. We fixed it by making the server send `Cache-Control: no-cache` and versioning the asset URLs, and a test now checks both. Lastly, the stress bucket in Section 4 surprised us, because we only noticed that our hand-crafted .45 was too low after looking at the learned value.

If we did this project again, we would start from the evidence instead of the model. We would try to get even a small set of real quiz histories early on, so we could check our assumptions before building everything on them. We would also add browser tests for the dashboard instead of relying on checking it by hand.

### Ideas for improvement

* **Parameter settings.** Fit or ask for the boosts, urgency factors and utilities instead of choosing them ourselves. The sensitivity table tells us where to spend the effort: the time cost, the utility of passing under stress, the mastery boosts and the urgency factors matter, and the stress added by an intense block does not. Using more DaysLeft states, or a continuous days variable, would also remove the bucket effect we described above.
* **Algorithm tweaks.** Replace the uniform Laplace prior with a Dirichlet prior centered on the hand-crafted CPTs (an informative prior with an equivalent sample size), so sparse real data shrinks toward our expert values instead of toward 0.5. Add EM for the hidden mastery. Replace the independent-marginals shortcut in the expected-utility calculation with a decision network (influence diagram) where the action is a node.
* **Experimental setup.** Collect consented student records, test on a held-out set with a calibration plot, and compare the planner with simple baselines (always light, always intense, a fixed rule) over the 14-day simulation using the same utility.
* **A different technique.** A dynamic Bayesian network would let mastery and fatigue carry over from day to day, so the model remembers past sessions. Planning the whole two weeks as a Markov decision process or POMDP, instead of choosing greedily one day at a time, could also schedule a rest day before a hard day.

Overall, we think the project shows the link between evidence, inference, utility and an actual calendar action pretty clearly. The next step would be to test and improve the assumptions behind those decisions. Having a working implementation does not mean the recommendations are already reliable for real students.

## 10. Running the project

From the repository root, install `requirements.txt` in your Python environment. These commands reproduce the data, the learning output, the tests, the offline demo and the figures:

```text
python -m pip install -r requirements.txt
python -m study_planner.cli simulate
python -m study_planner.cli learn
python -m pytest -q
python -m study_planner.cli demo
python -m study_planner.cli sensitivity
python -m study_planner.cli figures
python -m study_planner.cli serve
```

The dashboard is served at http://127.0.0.1:8000. The offline demo writes `.ics` files under `output/`. Live calendar use needs the OAuth setup in `docs/GOOGLE_SETUP.md`, and you turn it on explicitly with `demo --scenario struggling --google`. Credentials and tokens are kept out of version control.

### Implementation references

- `docs/MODEL.md` and `study_planner/config.py`: network states, probabilities, actions and utility constants.
- `docs/DATA.md` and `study_planner/simulate_data.py`: generation rules and dataset structure.
- `study_planner/learning.py`, `inference.py` and `decision.py`: parameter estimation, queries and expected utility.
- `study_planner/planner.py` and `calendar_api/`: scheduling and calendar backends.
- `study_planner/scenarios.py` and `demo.py`: student scenarios and the two-week simulation.
- `study_planner/sensitivity.py`: the one-at-a-time sensitivity experiment in Section 9.
- `study_planner/api.py`, `web/` and `tests/`: the dashboard and the automated checks.

We used pgmpy for the Bayesian network and exact inference, FastAPI for the API, plain HTML, CSS and JavaScript for the dashboard, matplotlib for the report figures and Google's Calendar API client for live events. Dashboard design guidance and attribution are in `docs/DASHBOARD.md`.
