Terence Tao's personal log on his experiences working on this project.

# Day 1 (Sep 26)

The initial response has been quite enthusiastic, and the pace is significantly faster than I envisaged. The project is receiving a lot of technical support at the back end, and formalization and mathematical tasks are being completed extremely rapidly. Here I think this project has an advantage over other Lean projects in that the atomic tasks to complete are very small and most of them do not require extensive expertise in either Lean or math.
It was important early on to have an agreed upon numbering system for the equations under study, which will hopefully stay stable for the duration of the primary goal of the project. Even refactoring eleven equations led to a lot of typos, I am glad I did not postpone the standardization of the numbering system until the project became far larger!

While automated tools, e.g., for autocompleting graph implications, will be absolutely necessary as the project scales larger, in the immediate term it seems that manual management of the project (e.g., through the now-standard "outstanding task" thread, and also through manual updating of the latest version of the Hasse diagram) is working for now. In the very short term, it's easier to deploy humans than to deploy automated tools.
Having some API for Magma relations will eventually be helpful. We are already beginning to see some general statements about equational laws (e.g., the observation that any equation of the form x = f(y,z,w,u) is equivalent to the equation x=y) that might be worth formalizing, but with our current setup we can only handle a few equational laws at a time.

The existing infrastructure of github, zulip, blueprint, and also my blog, is holding up well so far. I anticipate some scaling issues as the project gets bigger, though.

This is perhaps invisible to other users, but I am finding Github Copilot very useful for the mundane task of entering in new Lean theorems to prove, or updating the blueprint to incorporate the latest PR'ed results. Basically it provides an easy way to translate between Lean and LaTeX: for instance to convert Lean to LaTeX I paste in the Lean code as a comment, start typing the LaTeX, and it usually autocompletes to what I want, particularly if several examples of similar text is already in the file. The text in both Lean and LaTeX is very standardized (to assist in machine readability), and this seems to increase the effectiveness of Github Copilot.

# Day 2 (Sep 27)

This project has moved far, far quicker, and scaled up much much faster, than I had expected - only 48 hours in and already a large fraction of the implications are likely to be resolved soon! I thought the 3-week PFR project was fast, but this is an insane additional level of speed. It seems that projects that consist of extremely large numbers of independent pieces, each of which are easy to understand and attackable by a variety of methods, are a very good use case for these crowdsourced projects, and can really leverage the "wisdom of crowds" in ways that a highly centralized project cannot.

In particular, this is soon going to be a project that cannot be directed by just a small number of people; I think we will have to decentralize it into a loosely coordinated set of smaller groups working on different aspects of the problem. I am not sure exactly how we can facilitate that transition, but am looking forward to how the dynamics of the project evolve.

Automated tools to visualize the status of the project are going to be needed quite soon. Certainly the hand-drawn Hasse diagram that is supposed to guide the "outstanding tasks" is rapidly reaching the limits of usability.

# Day 3 (Sep 28)

After an extremely hectic two days, things are beginning to stabilize. The new Github project/issues workflow to manage tasks like completing the subgraph of implications is significantly more convenient on my end than the older approach of manually updating an "Outstanding tasks" thread, which was becoming extraordinarily time-consuming. It is perhaps too early to say for certain, but at this point I would recommend other collaborative Lean projects transition over to a Github project for task management.

I wanted to highlight a very insightful [comment on my blog](https://terrytao.wordpress.com/2024/09/25/a-pilot-project-in-universal-algebra-to-explore-new-ways-to-collaborate-and-use-machine-assistance/#comment-685895) from Tristan Stérin (founder of the BusyBeaver challenge) on how to manage these sorts of "high-entropy" crowdsourced formal projects.

Once we have automated tools to compile all the known implications and anti-implications from all submitted Lean files, and some way to display this data in various formats on the main web pages of the project, it seems that we can decentralize the operation of the project quite significantly; while some subprojects such as the Subgraph project would still require some central direction, I think we could be ready to open the door to arbitrary groups using arbitrary approaches to generate new portions of the implication graph, without the need for much coordination (other than what is listed in the new [CONTRIBUTING.md](https://github.com/teorth/equational_theories/blob/main/CONTRIBUTING.md) file).

I am looking forward to seeing how the proof_wanted approach to capturing all non-Lean contributions to the implication graph (both human-generated and computer-generated) integrates with the Lean contributions (formalized via `theorem` rather than `proof_wanted`). Figuring out a viable general workflow to combine formal contributions, human contributions, and other computer-generated contributions (such as AI-generated contributions) has been one of my main motivations for this project.

# Day 4 (Sep 29)

The project seems to be successfully decentralizing; in particular, there is now a lot of activity going on now that I am not fully aware of. This thread would be a good place for other participants to report on any progress not otherwise mentioned here, especially that which would be relevant to various other components of the project. (I guess this would be called a "stand-up meeting" in software engineering?)

For instance, I was delighted to recieve [#116](https://github.com/teorth/equational_theories/pull/116) from Franklin Dyer in which two old Putnam problems, which essentially asked to establish three implications between laws already in the database, were added to Subgraph.lean. I have since added them to the blueprint as well, and will also update the Hasse diagram accordingly.

As another spinoff activity, in [#80](https://github.com/teorth/equational_theories/pull/80) we managed to find a formula for the number of equational laws with n operations (up to relabeling, symmetry, and triviality), and will submit the resulting sequences to the OEIS. Technically this will be the first external output of this project! Also, since the proof of these formulae is already in the blueprint, I am planning to open some tasks to formalize their proofs in Lean, since the infrastructure to do so (as well as a suitable pool of contributors) is already in place...

Speaking of which, I certainly plan to write a paper on this project, probably submitted to a journal on formalized mathematics, which will discuss both the mathematical results of the project but also the workflow and experiences. This is still well into the future, after the primary goal of our project is completed, but I again encourage participants (or just casual observers) to share their impressions on this thread, as this may end up being part of the final paper. (See [this similar retrospective paper](https://arxiv.org/abs/1409.8361) on the Polymath8 project for a possible model.)

The task management workflow is now quite a painless experience for me, freeing up my time to deal with other aspects of the project, such as discussing how to transition smoothly from the current "semantic" Equation-based foundation of the project to a "syntactic" Law-based foundation. I am very grateful to the other moderators (Pietro Monticone , Shreyas Srinivas , and Joachim Breitner ) for taking the lead on running so much of the project!

# Day 5 (Sep 30)

While there is plenty of activity on many fronts, it is beginning to decentralize quite smoothly, and I no longer feel like I have to be involved in most of the different directions here. I mostly have been focusing on some more theoretical aspects to the project, such as slowly setting out tasks for the metatheory of equations and for formalizing the counts for the number of equations.

We have already established enough easy implications from the original set of ~22 million that there are only ~3 million unsolved implications remaining (up to equivalence). I am expecting some contributions from AI-assisted efforts to start coming in soon, as well as large-scale automated proving runs. We have made a lot of progress in assembling a stable infrastructure to receive these sorts of new inputs, and I am looking forward to see how these (as well as other more elementary implication chasing methods) reduce the count further. Also, we now have some data sets online with which others can start performing some data visualization and/or data analysis; hopefully there will be some interesting features to the implication graph that we will start to see.

The number of distinct equational laws with n operations is now on the OEIS as [A376640](https://oeis.org/A376640).

# Day 6 (Oct 1)

Looks like we are getting most of the way to having an automated generation of implications, statistics, and visualizations set up, which will be useful both for contributors who want to conduct runs on the remaining outstanding implications, and also for more casual observers who could use some "eye candy" and quick summaries of progress. Also, I hope that now we have a few partial data sets, that some interesting data visualization and data analysis from new participants will emerge.

Much of the time I devoted to the project today was over "big-endian/little-endian" type issues, such as which orientation of ordering on laws (or Hasse diagrams) to use, or which symbol to use for the Magma operation. In informal mathematics these are utterly trivial problems, but for a formal project it is important to settle on a standard, and it is much easier to modify that standard early in the project rather than later. So this is the sort of task that has to happen now. I am finding the polling feature of Zulip to be useful for this, and hopefully this type of participation will help decentralize the project and help the contributors feel like they are active stakeholders.

I did have some speculation over at [#Equational > Ideas for unknown implications](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Ideas.20for.20unknown.20implications) regarding a possible future "assembly line" type workflow in which different teams work independently on sequentially connected components of the project, but perhaps we have not yet scaled up our infrastructure and participation to reach that point yet.

# Day 7 (Oct 2)

Based on the polls, I requested one minor refactor of the codebase (reversing the order on laws), though this is relatively low priority and has not yet been implemented. The most striking progress today has been firstly on the front end, where we now have a nice [dashboard](https://teorth.github.io/equational_theories/dashboard/) for our results, and some significant new progress in whittling down the number of implications; at one point we thought we had achieved a huge reduction, proving or conjecturing 99.958% of all implications; while this was a reporting error, we still have a respectable 95% or so of implications resolved now once the most recent PRs resolve.

Another cute result in the literature is now formalized within the project: it turns out that Equation1571 is equivalent to being an abelian group of exponent 2 (which then obeys a whole slew of additional equations). This is an old result of Mendelsohn and Padmanabhan from 1975.

# Day 8 (Oct 3)

Several contributions made the verified component of implications inch up to 87% or so, with a large PR of conjectural implications still in review. We now have a very nice [experimental tool](https://nicholas.carlini.com/tmp/view.html) to explore the implication graph, which should help locate interesting areas of the graph to focus on to make further progress.

I've set up branch protection, and have had to learn the discipline of having to submit PRs and wait for CI like everyone else. It took some getting used to, but I think I have gotten the hang of it now, and presumably will stop regularly breaking the build going forward.

We rolled out the first major refactor today - a change in the magma operation symbol to make the Lean code compile significantly faster. Hopefully there will not be too many secondary impacts of this simple, but rather broad, change.

A [future research question](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Future.20directions) was resolved by Daniel Weber : it is now established (and proven in Lean in [#244](https://github.com/teorth/equational_theories/pull/244)) that the implication Equation3994 -> Equation3588 is false, but that all counterexamples were infinite. This is an early example of the type of result that is enabled by this sort of systematic search, as this implication was flagged as a possible candidate via the Vampire run.

# Day 9 (Oct 4)

Progress continues on several fronts. Most visibly, the completion rate of the implication graph is now an impressive 99.866%! (We will soon need more digits of precision on our percentage displays). This is largely thanks to the Vampire run, the positive implications of which have now been formalized in Lean. I'm very grateful to all the contributors who worked behind the scenes to build in mere days the infrastructure to efficiently accept large automated Lean contributions, reduce them to something that can be compiled by Lean in reasonable time, and interpret the output.

In fact I found myself with some surplus time for the first time in a week, as most components of the project are now proceeding more or less autonomously, and I could now just participate in the aspects where I felt I could make a contribution, rather than having to "put out fires".

Soon we will have exhausted most of the low hanging fruit, and it seems we will have about ten thousand challenging implications that are beyond the reach of automated provers or small finite magmas. This is where I expect the project to get more interesting, with human analysis of key examples becoming an important component. This is also a potential period in which AI assistance may also become useful.

There are some interesting discussions over at [#Equational > Future directions](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Future.20directions) on how one can use the increasingly complete data we have to explore other questions in universal algebra, and also some nascent attempts to experimentally probe the graph for insights. I am hoping we identify some anomalous structures centered around some equational laws that are mathematically interesting, but have not received much attention in previous literature.

I briefly mentioned this project in a recent interview (partially paywalled) at [the Atlantic](https://www.theatlantic.com/technology/archive/2024/10/terence-tao-ai-interview/680153/).

# Day 10 (Oct 5)

I learned today about the wiki feature of a github repository, and so this personal log is moving from the Lean Zulip to the Github wiki.

The [front web page](https://teorth.github.io/equational_theories/) is becoming increasingly user-friendly, I think.  We now have an official [implication explorer](https://teorth.github.io/equational_theories/implications/) to explore the implication graph through a clickable web interface, which among other things now has a nice "Prove this!" feature next to any unsolved implication to be taken to a Lean playground with the statements to be proven.  Many contributors are already using the explorer to identify "high-yield" implications that they can then attack with their favorite tools, whether it be theory or computer assistance.  In this direction, I would like to highlight [Zoltan Kocsis's account](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/A.20magma.20of.20order.20.3C.2013.20-.20for.20Equation2531.3F) of how he directs Prover9 and Mace4 to "dig through" the most promising veins associated to the highest yield outstanding problems.

Spent significant time today on "meta" discussions, including [whether to interpret the equation laws](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Possible.20refactor.20from.20Type*.20to.20Type.3F) in the `Type 0` universe, or arbitrary `Type *` universes.  This is a technical model-theoretic discussion, but has some important implications in the "back end" of the Lean formalization, in particular our eventual switch to "deep" interpretation of equation implications based on syntax instead of semantics, which will for instance allow us to utilize the duality symmetry of the equation graph.  We also had a [very productive meta discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Authorship.2C.20Security.2C.20and.20Red.20Teaming.20Project.20vulnerabil.2E.2E.2E) on authorship structure of any future paper on this project, code of conduct issues, and security vulnerabilities.  These are not issues I had thought much about when launching this project, but they are important, and especially ought to be discussed here if this project is to be viewed as a model for future large-scale collaborative mathematical projects.

The completion rate has ticked up to above 99%, with the production of finite counterexamples becoming more systematic and streamlined.  However, at some point we will presumably have to turn to infinite, or large finite counterexamples to complete the graph.  One promising proposal has just been introduced by [Pace Nielsen here](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/An.20old.20new.20idea).

# Day 11 (Oct 6)

Amusingly, a significant amount of progress was obtained mostly by fixing an accounting error - our count of missing implications counted some extra equations beyond the original 4694, and removing those lowered the outstanding implications to 1121 - or [just 440](https://github.com/teorth/equational_theories/blob/main/data/unknowns_10_06.txt) if we quotient out by equivalences and duality.  The end is in sight, with the completion rate up to an impressive-looking 99.9957%!  The linear magmas proposed yesterday have helped somewhat in getting this count down so low, though there are still many mysterious implications that are resistant to this approach.  I expect the last few stubborn holdouts to be quite challenging to dislodge, although progress has proceeded to date far faster than I had anticipated, so I may well be surprised on this.

We have started a [plan for the paper](https://github.com/teorth/equational_theories/wiki/Plan-of-paper), and had some [interesting discussions about authorship](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Authorship.2C.20Security.2C.20and.20Red.20Teaming.20Project.20vulnerabil.2E.2E.2E), with a tentative plan to use the [CRediT categories](https://docs.google.com/document/d/1aJxrQXYHW5U6By3KEAHrx1Iho6ioeh3ohNsRMwsoGPM/edit#heading=h.bkwyjpjjzcq0) (with our own interpretation and elaboration) in an appendix to list author's contributions.  We also discussed the possibility of attaching a second Github repository to this project to coordinate the writing, but not to attempt to make any significant changes to the organizational structure of the current repository.  (But if we were to do it all over again, we should probably have planned out the Github organizational structure and roles more thoughtfully.)

Thanks to Vlad Tsyrklevich, we now have a second (experimental) visualization tool: [Graphiti](https://tsyrklevi.ch/graphiti/), that lets one explore portions of the graph displayed as a Hasse diagram.  Hopefully this will also get integrated nicely with our equation explorer to find an appealing way to understand the geometry of this space!

# Day 12 (Oct 7)

Some slight movement in the completion statistics: the number of outstanding implications ticked downwards from 1121 to 999, with the linear magma counterexamples being formalized, and a few other implications resolved as well.  A new approach by Fan Zheng, based on studying equational laws that are "confluent" (have unique simplification), looks like it will settle two dozen or more additional implications, particularly those concerning [equation 477](https://teorth.github.io/equational_theories/implications/?477) and similar equations; see [this thread](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.20477).  We will be working on formalizing these somewhat intricate arguments.

Meanwhile, [equation 65](https://teorth.github.io/equational_theories/implications/?65) is proving [stubborn to resolve](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.2065.20-.3E.20Equation.20359) (I compared it to the village of Asterix and Obelix: "One small village of indomitable Gauls still holds out against the invaders...").  The key seems to be understanding its relation to [equation 1491](https://teorth.github.io/equational_theories/implications/?1491).  They are equivalent for finite or left-cancellative magmas, thus defeating a lot of counterexample constructions, but the infinite non-cancellative case remains mysterious.  Here is where I think the project is forcing us to discover new mathematical techniques to resolve implications, which will be a great outcome of the project.

There was some [quite insightful discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Future.20of.20Using.20ATPs) about the different ways in which automated theorem provers (ATPs) can be used in these sorts of Lean-based collaborative projects.  We have largely adopted the paradigm of using ATPs as external tools to generate first conjectures, then (somewhat opaque) auto-generated Lean proofs.  However, in the long term having these ATPs incorporated into Lean as tactics (somewhat similar to what is done in other languages such as Isabelle) may be the better solution.  It is also worth noting that the speed of the ATP paradigm may have come at the expense of developing some promising human-directed approaches to the subject, though I think now that the pure ATP approach is reaching its limits, and the remaining implications are becoming increasingly interesting, these other approaches are returning to prominence.  One possible interesting development is to convert semi-automated approaches (in which a human directs automated tools in a semi-mechanical fashion) into more fully automated approaches with an additional layer of scripting: see [this thread for discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/A.20magma.20of.20order.20.3C.2013.20-.20for.20Equation2531.3F). 

We're already beginning to see how the various tools can be used to work together.  As displayed on our [Equation Explorer](https://teorth.github.io/equational_theories/implications/), there are seven equations for which it is open whether [equation 65](https://teorth.github.io/equational_theories/implications/?65) implies them. The simplest is 359, so [our discussion has focused](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.2065.20-.3E.20Equation.20359) on whether 65 implies 359.  However, after [using our Graphiti tool to diagram these implications](https://teorth.github.io/equational_theories/graphiti/?render=true&implies=65,359,614,817,1426,1491,3862&highlight_red=65&highlight_blue=359,614,817,1426,1491,3862), it now appears that it is in fact the implication 65 => 1491, as well as its converse, which are the more critical implications to resolve.  This will hopefully help direct future progress on this front. 

# Day 13 (Oct 8)

The heady days of order of magnitude improvement in the outstanding implications are likely over, but progress is still being made (and, on the plus side from the maintainer end, we are no longer running around desperately trying to ensure that the project management tools are scaling up with the project).  The [raw number of unresolved implications](https://teorth.github.io/equational_theories/dashboard/) has been pared down to 950, largely thanks to increasing formalization of the anti-implications obtained from confluent laws - an idea introduced to the project by Fan Zheng, with some impressively rapid formalization by Joachim Breitner, and [much further discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.20477) on how to systematically exploit this idea.  We also have an additional 200 or so anti-implications conjecturally resolved, due to a bug in previous Vampire runs (revealed upon retesting Vampire against the implications we are studying by hand) that caused those runs to skip some statements to check.  After we quotient out by symmetries and duality, the number of independent statements we have to check drops down to roughly 300.  (There is some overlap here with the confluent progress, as Vampire's methods often seem able to detect confluence.)

A third new web tool will soon be joining [Equation Explorer](https://teorth.github.io/equational_theories/implications) and [Graphiti](https://teorth.github.io/equational_theories/graphiti): Zoltan Kocsis has released a prototype of [Finite Magma Explorer](https://totallyqed.com/fme/), which takes a given finite magma and tell you what equations it studies.  Already it is [being used](https://github.com/teorth/equational_theories/pull/430) to close off some anti-implications that we conjectured to hold from duality considerations, but had not yet been able to get around to establishing rigorously. All three tools are still being developed and integrated, with a lot of feature requests being quite rapidly.  We welcome feedback from casual observers!

Equations [65](https://teorth.github.io/equational_theories/implications/?65) and [1491](https://teorth.github.io/equational_theories/implications/?1491), which I have nicknamed "Asterix" and "Obelix" respectively, continue to defy theoretical understanding.  They exhibit no confluence properties, and cannot be distinguished by finite or linear magmas, but do have non-trivial models, such as `x ◇ y = ω x` in a field that contains a cube root of unity ` ω`, or `x ◇ y = y + 1` in the cyclic group of order 3.  It is slowly emerging that left-cancellability is the key: for instance, assuming "Asterix", the equation "Obelix" is in fact equivalent to left-cancellability.  Vampire is being deployed to see what are the consequences of left-cancellability failing, but so far the [results are inconclusive](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.2065.20-.3E.20left.20cancellability).

We've [had some discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Software.20tool.20for.20formal.20proof.20collaboration) on what the ideal collaboration platform for such projects might look like in the future.  While there are some potential useful new features, such as a specialized Lean playground (possibly run within a remote Gitpod) to allow casual participants to work with small fragments of the projects, such as formalizing a single lemma, there is a feeling that the current Github framework is largely "[good enough](https://en.wikipedia.org/wiki/Principle_of_good_enough)", and somewhat difficult to compete with at this point from a software platform built from scratch.

Modern AI tools, so far, are the "[dog that didn't bark in the night](https://en.wikipedia.org/wiki/The_Adventure_of_Silver_Blaze)".  We are making *major* use of "[good old-fashioned AI](https://en.wikipedia.org/wiki/GOFAI)", in the form of automated theorem provers such as [Vampire](https://en.wikipedia.org/wiki/Vampire_(theorem_prover)); but the  primary use cases of more modern large language models or other machine learning-based software thus far have been Github Copilot (to speed up writing code and Lean proofs through AI-powered autocomplete), and Claude (to help create our visualization tools, most notably [Equation Explorer](https://teorth.github.io/equational_theories/implications/), which [Claude charmingly named](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/.E2.9C.94.20What.20shall.20we.20name.20our.20interactive.20equation.20tool.3F) "Advanced Equation Implication Table" initially).  I have also found ChatGPT to be useful for getting me up to speed on the finer aspects of universal algebra.  I have been told from a major AI company in the first few days of the project that their tools were able to resolve a large fraction (over 99.9%) of the implications, but with quite long and inelegant proofs.  But now that we have isolated some particularly challenging problems, I believe these AI tools will become more relevant.

# Day 14 (Oct 9)

We have [not yet set up](https://github.com/teorth/equational_theories/issues/171) an automated log of the dashboard stats, so I had been manually recording them on the front page, but I guess this is a better place to manually store them for now.

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 30515           | 8147764         | 582132           | 13272284         | 941      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 197              | 12               | 732           |

So, the progress is inching forward, mostly by formalizing more of the confluence constructions obtained previously, and recording the results of Vampire's saturation-based counterexamples as conjectures.  [It has been proposed](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Is.20it.20plausable.20that.20all.20remaining.20implications.20are.20false.3F) in fact that all outstanding implications are in fact false, though perhaps there are some implications left out there with enormous proofs that are too unusual to be picked up by automated theorem provers.

There is finally a breakthrough on the siege of the "Asterix and Obelix" cluster (or "village"?) of laws: we now know (subject to checking) that the "Asterix" law 65 does not imply the "Obelix" law 1491!  The proof is [recorded in the blueprint](https://teorth.github.io/equational_theories/blueprint/asterix-chapter.html) and [discusssed here](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.2065.20-.3E.20left.20cancellability).  Daniel Weber has observed some minor issues with the argument, but has also proposed fixes and other improvements, and has [offered to take the lead](https://github.com/teorth/equational_theories/issues/463) on formalizing this anti-implication.  The method is based on first implementing a translation-invariant ansatz (reducing the problem to one resembling an IMO "functional equation" problem) and then solving that ansatz by a modified greedy algorithm on an infinite domain (we choose the integers, although pretty much any infinite abelian group without 2-torsion would have sufficed).  The method looks flexible and hopefully it can resolve the other open implications in this cluster, and perhaps also in related clusters.

We are encountering a technical issue that is slowing down our work - at some point, the codebase became extremely lengthy to compile (50 minutes in some cases).  This is one scaling issue that comes with large formalization projects; when the codebase is massive and largely automated, it is not enough for every contribution to compile; efficiency of compile time becomes a concern. [This thread](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/slow.20build) is devoted to tracking down the issue and resolving it.  While the process is still ongoing, I am very pleased to see that it is progressing without any active involvement on my part; apart from having Pietro and Shreyas as collaborators on the Github project to approve pull requests and perform maintainance, the contributors of this project have largely self-coordinated to perform various specialized subtasks of which I have only the barest direct interaction with.  For instance, all of the wonderful new visualization tools were developed by project volunteers; I offered some feedback on suggested additions to the user interface, but definitely did not micromanage the tasks.  Similarly, I have not actually touched any Lean code in over a week (other than for the barest of housekeeping, like moving a definition from one file to another); the formalization side of the project has largely been self-coordinated by relevant volunteers.  So the project is decentralizing more or less as I had hoped it would in its early days.

I am also pleased to see a very broad range of contributors, ranging from professional researchers and graduate students in mathematics or computer science, to various people from other professions with an undergraduate level of mathematics education.  This is one of the key advantages of a highly structured collaborative project - there are modular subtasks in the project that can be usefully contributed to by someone who does not necessarily have the complete set of skills needed to understand the entire project.  At one end, we are getting important insights from senior mathematicians with no prior expertise in Lean; we are getting volunteers to formalize a single theorem stated in the blueprint that requires only a relatively narrow amount of mathematical expertise; and we are getting a lot of invaluable technical support in maintaining the Github backend and various user interface front-ends that require little experience with either advanced mathematics or Lean.  Certainly most of the contributions coming in now are well outside of what I can readily produce with my own skill set, and it has been a real pleasure seeing the project far outgrow my own initial contributions.

# Day 15 (Oct 10)

We [will soon be setting up](https://github.com/teorth/equational_theories/pull/479) automated logging of statistics (and even backfilling from previous days, thanks to the magic of github rollbacks).  Nevertheless, here is the current snapshot of progress.

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 30515           | 8147764         | 582139           | 13272286         | 932      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 190              | 10               | 732           |

So, a relatively modest gain over yesterday, in which some of the conjectural anti-implications from Vampire were formalized.  However, progress is still advancing on other fronts; the recent breakthrough in the Asterix/Obelix cluster should soon be formalized, although [there are some unexpected obstructions in using the technique to resolve the other anti-implications](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.2065.20-.3E.20left.20cancellability).  Separately, [an infinite magma](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1661.20-.3E.201657.20-.20another.20one.20bites.20the.20dust) (a modification of a translation-invariant magma) was recently constructed by Zoltan Kocsis to resolve another anti-implication, with some hope that this method will generalize to handle others.

The issue leading to major slowdowns in build times [has been identified](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/slow.20build), and a fix has been implemented.  Unfortunately, the fix (which involved splitting up one of the core files `AllEquations.lean` into smaller files) caused some secondary issues, but these are also being fixed as well.  I was busy with other commitments for most of yesterday, but I was very pleased to see that the rest of the project community was able to come together and resolve these issues with close to zero involvement on my part.

These secondary issues, by the way, were caused by fragility in one of our early design choices, which was to make two lean files, `AllEquations.lean` and `Equations.lean`, the "ground truth" for recording all the equations that the project satisfies.  This was convenient at the time, since these files already existed and were the core of our Lean codebase.  However it meant that any changes to these files, such as splitting up the former, or removing an equation of the latter, [corrupted several of our visualization tools](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.20explorer.20data.20errors.3F).  We are slowly refactoring these tools to instead generate a JSON file of equations as the ground truth, and have all tools draw from that file.  These sort of "back end" issues are hard to anticipate (and at the start of the project, when the codebase is still small and many of the tools hypothetical, implementing these sorts of data flows feels like overengineering).  But it seems that it is possible to keep refactoring the codebase as one progresses, though if the project gets significantly more complex then I could imagine that this becomes increasingly difficult (I believe this problem is what is referred to in the software industry as "[technical debt](https://en.wikipedia.org/wiki/Technical_debt)").

The "age of automated theorem provers" in this project appears to be coming to a close.  Now the focus is returning to human-generated arguments for specific equations, with secondary efforts to generalize such individual proofs to larger classes of equations.  Hopefully automation can still help with the second task at least, but it is interesting to see the significant shift in focus and activity as we move from one phase of the project to the next.

# Day 16 (Oct 11)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582156           | 13272313         | 888      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 174              | 10               | 704           |

A lot of exciting progress, some of which is just now being formalized and will not show up in the above headline statistics for a day or two.  On the technical side, the number of explicit implications proven [was transitively reduced](https://github.com/teorth/equational_theories/pull/500) by Vlad Tsyrklevich, from 30,515 to 10,657, to improve compile times.  The confluence-based conjectures [continue to be formalized at a steady pace](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.20477), thanks to contributions by Amir Livne Bar-on, lyphyser, and others.  Several variants of the "Asterix !-> Obelix" anti-implication [have](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.2065.20-.3E.20left.20cancellability) [been](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1076.20!.3D.3E.203) discovered by Daniel Weber and Pace Nielsen, potentially resolving at least a hundred anti-implications (after applying duality) and there is hope that these sorts of arguments can be partially or fully automated.  Separately, Zoltan Kocsis has introduced a class of "modified translation-invariant models" that also have created [some new anti-implications](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1661.20-.3E.201657.20-.20another.20one.20bites.20the.20dust), for instance starting from 1661, and looks promisingly generalizable and automatable.  And, building on [his earlier contributions](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Central.20groupoids) understanding the central groupoid law 168, [Bhavik Mehta has shown](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.202126) that some laws (such as 2126) admit complete sets of rewriting rules despite not being confluent, and again there are prospects of automating these as well.  So a lot of the outstanding implications look very attackable in the near term.

# Day 17 (Oct 12)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582133           | 13272398         | 826      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 233              | 16               | 577           |

Steady progress on all previously reported fronts: the four methods previously discovered ("forcing" style infinite models, "modified translation-invariant models", "confluent law" verification, and "complete sets of rewriting rules") are in the process of being understood, (partially) automated, and deployed to various outstanding implications.  At this point it is not clear exactly how many of the outstanding implications will be resolved by these methods, but thus far we are seeing promising reductions in the raw counts.  (There will also be some cheap gains to be made once we have a good enough duality metatheory.)  Other methods are still being explored, such as [*-linear constructions](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Another.20approach.2C.20*-linear.20magmas) or [invariant-based arguments](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Automatically.20proving.20non-implications.20with.20invariants); so far, though, it seems that these arguments do not appear to rule out any additional implications, although they could provide simpler proofs of existing anti-implications.

Other than that, things are relatively quiet, with discussions about minor issues such as an [uncontroversial renaming of a particular operation we defined in Lean](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/.E2.9C.94.20Magma.2Eop.20vs.20MagmaLaw.2Eop), and [how to systematically benchmark and compare](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/RECORDS.20REQUEST.3A.20data.20and.20performance.20automated.20run.20metrics) the techniques we have developed over the course of the project.  But after the hectic pace of the last few weeks, a lessening of excitement is actually somewhat welcome...

# Day 18 (Oct 13)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582269           | 13272518         | 570      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 7                | 15               | 548           |

Our transitive closure algorithm now incorporates duality, permitting several duals of known results to be upgraded from "conjectured" to "proven", and we have also explicitly added as conjectures some results that had been worked out informally on the Lean Zulip.  Daniel Weber is [figuring out how to automate the greedy-algorithm technique](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1076.20!.3D.3E.203) that was successful in understanding the "Asterix" equation 65 (as well as some similar equations, namely 73, 1076, and the "Obelix" equation 1491), though the automated code we are employing is not optimal yet.  Meanwhile, a modification of the greedy approach was discovered by Pace Nielsen that looks like it gives the anti-implication "Obelix does not imply Asterix", finishing off the entire Asterix-related cluster of problems.

It seemed like the right time to put out a [blog post](https://terrytao.wordpress.com/2024/10/12/the-equational-theories-project-a-brief-tour/) describing our progress so far.  Among other things, this prompted a [new discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/How.20could.20machine.20learning.2FAI.20be.20deployed.20on.20this.20project.3F) on how to incorporate machine learning tools into the project, with some interesting proposals already floated.  The blog post has already also indirectly inspired a [new Wikipedia article on central groupoids](https://en.wikipedia.org/wiki/Central_groupoid) ([equation 168](https://teorth.github.io/equational_theories/implications/?168), in our numbering system).

One random observation: this project requires a combination of quite distinct, but essential, components: online collaborative research (in the style of "[Polymath](https://en.wikipedia.org/wiki/Polymath_Project)", but in this case conducted via the [Lean Zulip](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/)) + formal verification (Lean) + modern project management tools (Github) + data visualization tools ([Graphviz](https://graphviz.org/) + homebrewed tools) + automation (mostly automated theorem provers and back end data management, for us) + broad and diverse participation (academic/non-academic, junior/senior, math/CS/software engineering, etc.) + community standards (which we mostly codify using [CONTRIBUTING.md](https://github.com/teorth/equational_theories/blob/main/CONTRIBUTING.md)). Previous projects had some subset of these components, but not all; and our project would be nowhere near as effective (or perhaps completely infeasible) if one or more of these components was removed.  (Still waiting for the "+AI" component of the equation, though. For projects even larger than this, I expect to also see a "+funding" term.)

# Day 19 (Oct 14)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582279           | 13272538         | 540      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 7                | 15               | 518           |

Only modest movement in the topline stats, but a lot of progress coming down the line.  Bernard Reinke has used a simple translation-invariant magma to [disprove some open anti-implications from 1648](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1648.20!.3D.3E.20206).  It also looks like [1659 might be non-trivially confluent](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.202126), using an infinite system of rewriting rules, as worked out through discussion between lyphyser, Daniel Weber, Fan Zheng, Bhavik Mehta, and [ChatGPT](https://chatgpt.com/share/670ce7db-8a44-800d-a5dc-8462c12eca3b) - thus potentially being an actual direct use of modern AI in the research side of the project.  Zoltan Kocsis has [separately resolved the implications from 1659](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Hard.20problems.20and.20negative.20results) by the modified translation invariant magma approach, and plans to use it as a  model example of the method in the forthcoming blueprint chapter on this approach.  And Daniel Weber has managed to automate the greedy algorithm approach, and [tested it on the 36 outstanding hypothesis equations (up to equivalence and duality)](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1076.20!.3D.3E.203), and it appears to work for about 15 of them.  The automation does not yet produce Lean code, but it should at least generate conjectures on the dashboard soon.  So I expect a lot of movement by tomorrow!

An [interesting numerical coincidence has been spotted](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Numerical.20coincidence.3A.20476.20~.20503), now that we have enough of the implication graph completed to notice it: there are "twin" equations, such as [124](https://teorth.github.io/equational_theories/implications/?124) and [1119](https://teorth.github.io/equational_theories/implications/?1119), which imply and are implied by exactly the same set of equations, but are not equivalent or dual to each other.  At present we have no plausible explanation for this phenomenon.  I am hoping that there will be more of these "experimental mathematics" discoveries emerging in the future, though of course it would be good to completely resolve the implication graph first.

Speaking of which, we have just launched a "betting pool" (in the [form of a poll](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Thoughts.20and.20impressions.20thread/near/476812149)) on what the implication graph will look like in a year: will all outstanding implications resolve to false, will there be a few holdouts (or a lot of holdouts), or some deep positive implication that all previous methods have missed?  All are welcome to come "place a bet"! 

Some [interesting further suggestions](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/How.20could.20machine.20learning.2FAI.20be.20deployed.20on.20this.20project.3F) have been made on how machine learning could be deployed on this project going forward.  There was also a [nice discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/From.20graph.20ql.20.2B.20infra.20to.20pipelines.20.2B.20agents) on whether this project (or future, even larger-scale projects) could at some point be hosted on a managed graph database service such as [Neptune](https://en.wikipedia.org/wiki/Amazon_Neptune), although this would require either funding or donated credits.  

# Day 20 (Oct 15)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582314           | 13272679         | 364      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 26               | 64               | 274           |

A significant chunk of the progress made in recent days has been either formalized or explicitly stated as a conjecture, leading to a sizeable reduction in the headline count of outstanding statistics.  And more is to come: Daniel Weber has [almost completed his automated run](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1076.20!.3D.3E.203/near/476933251) of greedy algorithm approaches to the outstanding equations, and identified ten new equations which should be completely resolvable by these techniques.  There are also an additional three equations (713, 1289, and 1447) with an interesting new phenomenon - the greedy algorithm for these equations does close, but only barely, with a sizeable SAT-solver calculation required.  This may create proofs of anti-implications (or possibly even implications, which would go against our [current conventional wisdom](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Thoughts.20and.20impressions.20thread/near/476812149)) that are so long that it would be non-trivial to formalize and verify them in Lean!  It will be interesting to see what happens with these three equations.

The mysterious "twinning" phenomenon alluded to yesterday is [being explored further](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Numerical.20coincidence.3A.20476.20~.20503) by Vlad Tsyrklevich and others.  There is both numerical and theoretical evidence to suspect that this phenomenon is at least partly an artefact of our truncation of the implication graph to short laws, but something is still going on that we don't understand here.

Several further ideas for applying machine learning to this project [were proposed](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/How.20could.20machine.20learning.2FAI.20be.20deployed.20on.20this.20project.3F) by many participants.  It will take time to implement most of these suggestions, but some efforts are now underway.

Bernard Reinke has [discovered a non-abelian version of the translation-invariant magma construction](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1648.20!.3D.3E.20206/near/476985846), which looks like it disproves the implication 206 => 1648, and can be interpreted geometrically in terms of an infinite planar 3-regular graph.  This particular anti-implication is also on track to be established by the automated greedy algorithm method, but this alternate construction may be more human-comprehensible and suggest approaches for remaining unresolved implications.  This is similar to my experience in mathematical research as a whole: one technique may the first to solve problem X, but this by no means invalidates other approaches to solve the same problem, as often the different techniques generalize in different ways, or generate different insights, perspectives, or conceptual frameworks for these class of problems.

Michael Bucko is [experimenting with ways to visualize the Lean codebase](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/3.20categories.20in.20UMAP.20after.20tokenization.20of.20theorems).  It's still being tinkered with - much of the codebase is automatically generated and reduced, and these processes may create artefacts in the visualization - but there could well be insights (or at least some pleasing "eye candy") to come out of such visualizations.

Zoltan Kocsis, who contributed hugely to this project already, has had to step away for a few weeks to focus on other obligations.  He wrote a [very nice record of his impressions working on the project](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Thoughts.20and.20impressions.20thread/near/477010864), which I recommend reading.

# Day 21 (Oct 16)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582315           | 13272680         | 362      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 71               | 111              | 180           |

Most of the headline progress today comes from Daniel Weber [completing the automated runs](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1076.20!.3D.3E.203/near/476933251) of the greedy algorithm method, which knocked out a large fraction of the remaining implications (conjecturally at least), and Joachim Breitner, [who formalized](https://github.com/teorth/equational_theories/pull/599) Reinke's tree-based construction.  At the time of writing, only nineteen equations (up to equivalence and duality) remain to be analyzed for this project!  There is already an advance on two of them, the "Dupont/Dupond" pair 63/1692 (a variant of the Asterix/Obelix pair 65/1491); Pace Nielsen has just completed a modification of the (translation-invariant) greedy algorithm approach which looks like it can resolve the 24 implications stemming from this pair (and its duals). Bernard Reinke is also making [some preliminary progress](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/1841.20.3F.3D.3E.20203) on another outstanding implication 1841->203.  

We have started [collecting together the "bag of tricks" for analyzing equations](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Ways.20to.20analyze.20a.20given.20equation) that we have acquired in the course of this project; this will likely become a section in our paper.  

Vlad Tsyrklevich [has pointed out](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Thoughts.20and.20impressions.20thread/near/477150727) that we are not systematically recording ways to replicate our automated results.  This had not been a previous consideration, since in my mind at least the main "product" of the project was to be the Lean-formalized implication graph, rather than the code used to generate it; however, the processes used to generate that graph have been at least as interesting as the graph itself.  We will need to have further discussion on this point.

One small observation: this project has often been moving too fast for the blueprint to catch up.  In past formalization projects, typically one contributor would write a human-readable version of a lemma and its proof in the blueprint, another may then formalize the statement of the lemma in a Lean file, and a third contributor may then formalize the proof.  Here, the pace is such that when a human-discovered proof of an implication is found, there are volunteers to immediately state and prove it in Lean, bypassing the blueprint altogether, or alternatively updating the blueprint some time after the formalization.  This is perhaps an inevitable consequence of this project being about discovering new theorems rather than formalizing existing ones, but it is interesting to note the change in workflow as a consequence.  

# Day 22 (Oct 17)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582315           | 13272680         | 362      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 90               | 140              | 132           |

A relatively quiet day today.  Daniel Weber's greedy algorithm run has now been fully implemented on the conjectural level, and we do not expect any further progress from a "pure" greedy approach in which we try to fill in the multiplication table one entry at a time, making the minimum number of changes needed at each step.  However, Pace Nielsen's "modified" greedy approach, mentioned yesterday, remains a promising approach to resolve future implications (although oen of the previous instances of this approach required some [technical corrections](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Obelix.3A.20joining.20two.20approaches)).  Meanwhile, Bernhard Reinke has extended his nonabelian translation invariant approach to obtain [another anti-implication](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/1648.20!.3D.3E.20206/near/477378333) (though this one also be covered by the greedy approach).

The "highest yield" equation remaining is [1485](https://teorth.github.io/equational_theories/implications/?1485); resolving this equation would settle 38 implications after duality.  A preliminary thread for attacking it has been launched [here](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/1485).  On the one hand, it has three variables, which seems to make it impervious to most of our previous techniques, which generally only work for equations with one or two variables.  On the other hand, it is a weaker version of the central groupoid law [168](https://teorth.github.io/equational_theories/implications/?168), which is fairly well understood, so perhaps we will need to adapt some techniques from that literature.

There was some discussion ([here](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Thoughts.20and.20impressions.20thread/near/477304644) and [here](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/A.20final.20end-to-end.20theorem.20in.20Lean)) about what the final state of the equational graph should be.  Right now only a fraction of the graph is explicitly formalized in Lean; most of it is "implicitly" recovered from the explicit portion through transitivity and duality.  But a fully explicit formalization may be a desirable end goal, if we can figure out how to "compress" the Lean formalization efficiently enough that it can still compile in a reasonable amount of time.

# Day 23 (Oct 18)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582315           | 13272680         | 362      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 91               | 141              | 130           |

Another slow day; Bernard Reinke used the infinite tree construction to (conjecturally) [settle one more anti-implication](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/1841.20.3F.3D.3E.20203), and hence its dual, but otherwise there has been no movement in the headline stats, although I expect a big transfer from the "conjectured" category to the "proved" category when the large tranche of implications currently conjecturally falsified by Daniel Weber's automated greedy algorithm becomes formalized into Lean.

Speaking of which, there is [now some debate](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/terminology.20of.20conjecture.2Fproof) as to whether the term "conjecture" is the appropriate one to describe results that have been informally proved, or proved by some non-Lean computer code, but have not yet been formalized in Lean.  This terminology was [selected semi-arbitrarily](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Lean.20script.20for.20extracting.20current.20set.20of.20implications/near/473366542) about two weeks ago, but perhaps it is time to revisit it.

Joe McCann [has volunteered](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Equation.20Explorer.20Enhancements) to make various enhancements to our primary "[Equation Explorer](https://teorth.github.io/equational_theories/implications/)" visualization tool, which is already acquiring some nice new features, such as the ability to export statistics of the graph to a CSV file.

A [little bit of progress](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/1485) on the highest-yield target of [1485](https://teorth.github.io/equational_theories/implications/?1485); it has an intriguing graph-theoretic interpretation in terms of directed graphs with some special paths of length two, and a special axiom relating to cycles of length five.  Will Sawin suggests that we should now look for directed graphs with few five-cycles to find interesting classes of examples.  Hopefully more progress will be made on this front.

# Day 24 (Oct 19)

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No proof |
|-----------------|-----------------|------------------|------------------|----------|
| 10657           | 8167622         | 582316           | 13272681         | 360      |

Of the unproven claims, we conjecturally have

| Explicitly true | Implicitly true | Explicitly false | Implicitly false | No conjecture |
|-----------------|-----------------|------------------|------------------|---------------|
| 0               | 0               | 92               | 142              | 126           |

Progress is inching forward.  Bernhard Reinke [formalized the anti-implication](https://github.com/teorth/equational_theories/pull/639) that was informally obtained yesterday, and Pace Nielsen and I [independently resolved the "Dupont !=> Dupond" anti-implication](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Proposed.20new.20target.3A.2063.20and.201692.20.28.22Dupont.20and.20Dupond.22.29/near/477755611), at least informally, though the proof could conceivably be simplified. Pace also found a non-commutative translation-invariant greedy construction to (informally) [resolve a further implication](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Equation.20879.20!.3D.3E.204065).

There was some [extensive discussion](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Automatically.20proving.20non-implications.20with.20invariants) on how one should convert from equations to laws and vice versa, and how this interacts with type universe issues.  Now that the implication graph is almost complete, some of these issues have become almost moot, but they remain relevant for the long-term goal of obtaining an exportable "final state" of the implication graph and its Lean justification, which also has its [own ongoing discussion](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/A.20final.20end-to-end.20theorem.20in.20Lean).

Some more additions to the blueprint recently, most notably [Cody Roux's contribution of a chapter on rewriting theories](https://teorth.github.io/equational_theories/blueprint/rewriting-chapter.html), and Zoltan Kocsis's [contribution on infinite magma constructions](https://teorth.github.io/equational_theories/blueprint/infinite-magma-constructions-chapter.html) (which also incorporates material from some chapters from previous versions of the blueprint.

A [few additional examples and observations were made](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/1485) on "weak central groupoids" (1485), but we are still far from obtaining a good understanding of these objects, and in particular constructing more exampes of such magmas that could be used to disprove several open outstanding implications.

Some [machine learning tools have been applied](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Machine.20learning.2C.20first.20results) to the (nearly complete) implication graph, and it does appear that the graph is largely learnable by a standard neural network. It is not clear yet what features of the graph are being used by the network to discover it, though.


