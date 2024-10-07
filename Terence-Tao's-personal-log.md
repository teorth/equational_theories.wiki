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

