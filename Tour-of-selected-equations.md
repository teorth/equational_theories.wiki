## Equation [1 `x = x`](https://teorth.github.io/equational_theories/implications/?1): the trivial law

This is the weakest law, satisfied by all magmas.  No other law is equivalent to this law.

## Equation [2 `x = y`](https://teorth.github.io/equational_theories/implications/?2): the singleton law

This is the strongest law, satisfied only by the trivial magmas: the singleton and empty magmas. Many laws are equivalent to this law; informally, they are so ``overdetermined'' that they can only be satisfied by trivial magmas. In fact, from our list of 4694 laws, exactly 1495 other laws are equivalent to this one.

## Equations [14 `x = y ◇ (x ◇ y)`](https://teorth.github.io/equational_theories/implications/?14), [29 `x = (y ◇ x) ◇ y`](https://teorth.github.io/equational_theories/implications/?29): 2001 Putnam laws

Problem A1 of the 2001 Putnam asked to show (in our language) that [Equation 14 implies Equation 29](https://teorth.github.io/equational_theories/blueprint/implications-chapter.html#14_implies_29). In fact, the two laws are equivalent.  (Idempotent) magmas obeying the Putnam laws [are equivalent](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Thoughts.20and.20impressions.20thread/near/493637245.2E01) to a directed version of a Steiner triple system, known as a Mendelsohn directed triple system.

## Equation [43 `x ◇ y = y ◇ x`](https://teorth.github.io/equational_theories/implications/?43): the commutative law

One of the most famous laws in all of algebra.

## Equation [46 `x ◇ y = z ◇ w`](https://teorth.github.io/equational_theories/implications/?46): the constant law

A very strong law, that makes the entire multiplication table constant.

## Equations [65 `x = y ◇ (x ◇ (y ◇ x))`](https://teorth.github.io/equational_theories/implications/?65) "Asterix", and [1491 `x = (y ◇ x) ◇ (y ◇ (y ◇ x))`](https://teorth.github.io/equational_theories/implications/?1491) "Obelix"

A surprisingly subtle pair of equations to analyze, see [this discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.2065.20-.3E.20left.20cancellability).  The ["Asterix" equation implies the "Obelix" equation for finite magmas, but not for infinite ones](https://teorth.github.io/equational_theories/blueprint/asterix-chapter.html); [similarly for the converse implication](https://github.com/teorth/equational_theories/issues/543).  The analysis of this pair led us to develop "greedy" methods for constructing counterexamples, which has turned out to be a fruitful and flexible approach that (after suitable modifications) resolved many other challenging implications.

## Equation [168 `x = (y ◇ x) ◇ (x ◇ z)`](https://teorth.github.io/equational_theories/implications/?168): the central groupoid law

This law defines [central groupoids](https://en.wikipedia.org/wiki/Central_groupoid), which are magmas with some interesting combinatorial structure.  For instance, all finite central groupoids have a cardinality that is necessarily a square number.  [This paper of Knuth](https://teorth.github.io/equational_theories/blueprint/sect0001.html#knuth) establishes many of the basic properties of these objects.

## Equations [381 `x ◇ y = (x ◇ z) ◇ y`](https://teorth.github.io/equational_theories/implications/?381), [3722 `x ◇ y = (x ◇ y) ◇ (x ◇ y)`](https://teorth.github.io/equational_theories/implications/?3722), [3744 `x ◇ y = (x ◇ z) ◇ (w ◇ y)`](https://teorth.github.io/equational_theories/implications/?3744): 1978 Putnam laws

Problem A4 of the 1978 Putnam asked to show (in our language) that [Equation 3744 implies Equations 3722 and 381](https://teorth.github.io/equational_theories/blueprint/implications-chapter.html#3744_implies_3722_381). This Putnam question referred to 3744 as a "bypass law".

## Equation [387 `x ◇ y = (y ◇ y) ◇ x`](https://teorth.github.io/equational_theories/implications/?387): a law from MathOverflow

[This response by pastebee](https://mathoverflow.net/a/450905/766) to a [MathOverflow question](https://mathoverflow.net/questions/450890/is-there-an-identity-between-the-commutative-identity-and-the-constant-identity) established that there was an equational law strictly between the constant law 46 and the commutative law 43, namely Equation 387.

## Equation [477 `x = y ◇ (x ◇ (y ◇ (y ◇ y)))`](https://teorth.github.io/equational_theories/implications/?477): a confluent law

This law is a non-trivial example of a _confluent law_: a law in which every word has a unique shortest reduction using the law.  This makes it possible to easily determine which other equations are implied by this law, giving anti-implications that were not obtainable by other means.  See [this discussion](https://leanprover.zulipchat.com/#narrow/stream/458659-Equational/topic/Equation.20477).

## Equation [543 `x = y ◇ (z ◇ (x ◇ (y ◇ z)))`](https://teorth.github.io/equational_theories/implications/?543): Tarski's axiom

In 1938, Tarski showed that this law describes abelian groups: a magma obeys this law if and only if it has the structure of an abelian group, for which the magma operation is given by subtraction: `x ◇ y = x - y`.

## Equation [854 `x = x ◇ ((y ◇ z) ◇ (x ◇ z))`](https://teorth.github.io/equational_theories/blueprint/854-chapter.html): A "liquid" law.

Most laws tend to feel either "solid", in that their models have a lot of algebraic structure (or are forced to be almost trivial), or "gaseous", in that there is extensive freedom in their models, and little structure.  This law is at an unusual intermediate state, that one might call "liquid".  One the one hand, it [implies many other laws](https://teorth.github.io/equational_theories/graphiti/?render=true&highlight_red=854&implies=854) and its models have intriguing structure, including a an associated directed graph and pre-order.  Its free magma, while difficult to describe, does obey some interesting laws, such as a unique factorization property that can already be used to refute some implications.  On the other hand, there are many sporadic solutions, including a [specific example of order 12](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Outstanding.20equations.2C.20v1/near/478094170) that was discovered through an ATP and could also refute implications.  Furthermore, given a finite magma solving this law, it is often possible to extend it by adding one more element, in sharp contrast to say the situation with finite groups, creating quite a large class of additional examples of this law.


## Equations [917 `x = y ◇ ((y ◇ y) ◇ (x ◇ y))`](https://teorth.github.io/equational_theories/implications/?917) "Hardy",  [1729 `x = (y ◇ y) ◇ ((y ◇ x) ◇ y)`](https://teorth.github.io/equational_theories/implications/?1729) "Ramanujan", and [2541 `x = (y ◇ ((y ◇ y) ◇ x)) ◇ y`](https://teorth.github.io/equational_theories/implications/?2541) "Littlewood"

Three closely related equations.  They are [known to be equivalent for finite magmas](https://leanprover.zulipchat.com/#narrow/channel/458659-Equational/topic/Outstanding.20equations.2C.20v1).  For infinite magmas, Ramanujan implies Littlewood, but the other five implications between these laws are now known to be false (with [rather sophisticated counterexamples](https://teorth.github.io/equational_theories/blueprint/1323-chapter.html) in some cases).

## Equation [1485 `x = (y ◇ x) ◇ (x ◇ (z ◇ y))`](https://teorth.github.io/equational_theories/implications/?1485): the weak central groupoid law

A weaker form of the central groupoid law (Equation 168).  Has some intriguing structure; for instance, all known finite examples have cardinality that is either a perfect square, or twice a perfect square, and such weak central groupoids can be associated to a directed graph obeying an intriguing axiom on its 5-cycles.  A specific such example, of order 32, has led to the development of a "twisting semigroup" method that can rule out a small number of select implications.  Discussed extensively [here](https://teorth.github.io/equational_theories/blueprint/weak-central-groupoids-chapter.html).

## Equation [1571 `x = (y ◇ z) ◇ (y ◇ (x ◇ z))`](https://teorth.github.io/equational_theories/implications/?1571): a law for abelian groups of exponent 2

It was shown [by Mendelsohn and Padmanabhan](https://teorth.github.io/equational_theories/blueprint/sect0001.html#mendelsohn-padmanabhan) that [this law characterizes abelian groups of exponent 2](https://teorth.github.io/equational_theories/blueprint/implications-chapter.html#1571_impl).

## Equation [1689 `x = (y ◇ x) ◇ ((x ◇ z) ◇ z)`](https://teorth.github.io/equational_theories/implications/?1689): a non-trivially singleton law

This law was [identified by Kisielewicz](https://teorth.github.io/equational_theories/blueprint/sect0001.html#Kisielewicz2) as a law that collapses to the singleton law 2, but all known proofs are [surprisingly lengthy](https://teorth.github.io/equational_theories/blueprint/implications-chapter.html#1689_equiv_2).

## Equation [4512 `x ◇ (y ◇ z) = (x ◇ y) ◇ z`](https://teorth.github.io/equational_theories/implications/?4512): the associative law

One of the most famous laws in all of algebra.

## Equations [3588 `x ◇ y = z ◇ ((x ◇ y) ◇ z)`](https://teorth.github.io/equational_theories/implications/?3588), [3994 `x ◇ y = (z ◇ (x ◇ y)) ◇ z`](https://teorth.github.io/equational_theories/implications/?3944): An Austin pair

It was shown as part of this project that 3944 and 3588 form an "Austin pair": Equation 3944 implies Equation 3588 [for finite magmas](https://teorth.github.io/equational_theories/blueprint/infinite-model-chapter.html#finite_imp_3994_3588), but [not for infinite magmas](https://teorth.github.io/equational_theories/blueprint/infinite-model-chapter.html#non_imp_3994_3588_thm).

## Equation 5093 `x = y ◇ (y ◇ (y ◇ (x ◇ (z ◇ y))))`: A conjectural Austin law

An Austin law is a law which has infinite models, but no non-trivial finite models (equivalently, this law and the trivial law (Equation 2) form an Austin pair).  [Kisielewicz showed](https://teorth.github.io/equational_theories/blueprint/sect0001.html#Kisielewicz2) that [this law has no non-trivial finite models](https://teorth.github.io/equational_theories/blueprint/infinite-model-chapter.html#5093-nontrivial), but it remains open whether there is an infinite model.

## Equation 26302 `x = (y ◇ ((z ◇ x) ◇ w)) ◇ (x ◇ w)`: the natural central groupoid law

It was shown [by Knuth](https://teorth.github.io/equational_theories/blueprint/sect0001.html#knuth) that [this law characterizes](https://teorth.github.io/equational_theories/blueprint/implications-chapter.html#natural-central-groupoid) "natural central groupoids", which, up to isomorphisms, are Cartesian squares `S × S` with magma operation `(a,b) ∘ (c,d) = (b,c)`. These are special cases of central groupoids (Equation 168).

## Equation 28770 `x = (((y ◇ y) ◇ y) ◇ x) ◇ (y ◇ z)`: An Austin law

[Kisielewicz showed](https://teorth.github.io/equational_theories/blueprint/sect0001.html#Kisielewicz2) that this law is an Austin law: [it has no non-trivial finite models, but it has an infinite model](https://teorth.github.io/equational_theories/blueprint/infinite-model-chapter.html#kis-thm2).  He also showed there is no shorter Austin law.

## Equations 56085 `x ◇ (y ◇ z) = (x ◇ y) ◇ (x ◇ z)`, 60491 `(x ◇ y) ◇ z = (x ◇ z) ◇ (y ◇ z)`: Self-distributive laws

These [self-distributive laws](https://ncatlab.org/nlab/show/self-distributive+operation) arise in the theory of [racks](https://ncatlab.org/nlab/show/rack) and [quandles](https://ncatlab.org/nlab/show/quandle).  Magmas obeying these laws are known as shelves, and their multiplication tables are known as Laver tables.


## Equation 345169 `x = (y ◇ ((x ◇ y) ◇ y)) ◇ (x ◇ (z ◇ y))`: the Sheffer stroke law

It was shown [by McCune, Veroff, Fitelson, Harris, Feist, and Wos](https://teorth.github.io/equational_theories/blueprint/sect0001.html#mccune_et_al) that [this law defines](https://teorth.github.io/equational_theories/blueprint/implications-chapter.html#sheffer) the [Sheffer stroke](https://en.wikipedia.org/wiki/Sheffer_stroke).

## Equation 374794 `x = (((y ◇ y) ◇ y) ◇ x) ◇ ((y ◇ y) ◇ z)`: An Austin law

It was shown [by Kisielewicz](https://teorth.github.io/equational_theories/blueprint/sect0001.html#Kisielewicz) that this law is an Austin law: [it has no non-trivial finite models, but it has an infinite model](https://teorth.github.io/equational_theories/blueprint/infinite-model-chapter.html#kis-thm).

## Equation 906021: `x ◇ (y ◇ (x ◇ x)) = (x ◇ y) ◇ (x ◇ x)`: The second Jordan law

The second law of a [Jordan algebras](https://en.wikipedia.org/wiki/Jordan_algebra).  (The first is the commutative law, Equation 43.)

## Equations 910472 `x ◇ (y ◇ (x ◇ z)) = (x ◇ (y ◇ x)) ◇ z`, 930594 `x ◇ ((y ◇ z) ◇ y) = ((x ◇ y) ◇ z) ◇ y`, 914612 `x ◇ (y ◇ (x ◇ z)) = ((x ◇ y) ◇ x) ◇ z`, 916037 `x ◇ (y ◇ (z ◇ y)) = ((x ◇ y) ◇ z) ◇ y`, 936498 `(x ◇ y) ◇ (z ◇ x) = (x ◇ (y ◇ z)) ◇ x`, 921941 `x ◇ ((y ◇ z) ◇ x) = (x ◇ y) ◇ (z ◇ x)`: the Bol-Moufang axioms

The first two equations 910472, 930594 are the axioms for [left and right Bol loops](https://en.wikipedia.org/wiki/Bol_loop) (if one also assumes the loop axiom that an identity element exists).  A [Moufang loop](https://en.wikipedia.org/wiki/Moufang_loop) is a loop that is both left Bol and right Bol; this is equivalent (for loops) to any one of the other four equations 914612, 916037, 936498, 921941 holding.

## Equation 42323216 `x = y ◇ ((((y ◇ y) ◇ x) ◇ z) ◇ (((y ◇ y) ◇ y) ◇ z))`: the Higman-Neumann axiom

This axiom characterizes division in a (not necessarily abelian) group, as was [worked out by Higman and Neumannin in 1956](https://mathscinet.ams.org/mathscinet/relay-station?mr=57866).  [It is one of the shortest such axioms](https://www.cs.unm.edu/~mccune/projects/gtsax/).