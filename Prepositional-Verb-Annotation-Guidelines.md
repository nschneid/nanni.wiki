New Guidelines for Annotating Prepositional Verbs
=================================================

Nathan Schneider  
Meredith Green  
July 11, 2015

When it comes to determining what qualifies as a multiword expression (MWE), verb+preposition combinations are notoriously difficult. We focus here on __prepositional verbs__ like _come across_. (This document should be considered an addendum to the original [MWE Annotation Guidelines](../MWE-Annotation-Guidelines).)

Prepositional verbs are limited to cases where syntactically, the preposition takes a complement (object). This EXCLUDES:

  - Intransitive combinations like _He **woke up**._
  - Combinations in the verb-particle construction. These participate in an alternation where the particle may follow the verb, or its direct object: _He **woke up** all the sleeping children._ ↔ _He **woke** all the sleeping children **up**._ The particle is said to be intransitive, though the verb is transitive.

For the high-frequency prepositions _about_, _at_, _by_, _for_, _from_, _of_, _on_, _in_, _to_, and _with_, we reviewed most of the verb+transitive preposition combinations previously annotated as MWEs in the [STREUSLE](http://www.ark.cs.cmu.edu/LexSem/) corpus. [We did not find any with _as_.] We observed that many of the prepositions have a natural [preposition supersense](http://tiny.cc/prepwiki) that would be eclipsed if it is treated an an integral part of the verb semantics. Thus, we decided to limit the "strong" MWE analyses to cases with the tightest possible relationship between the verb and the preposition. Remaining cases could be analyzed as (possibly productive/not fully opaque) collocations, a.k.a. "weak" MWEs.

Integral Prepositions
---------------------

The criterion for strong verb+preposition MWEs is that the preposition cannot be omitted without markedly altering the meaning of the verb. We say that such a preposition is "integral" to the verbal semantics. To assess this for a particular combination, we apply the following test:

> In response to a declarative sentence with the verb+preposition combination, is there a natural way to query the circumstances of the verbal event using the verb, but not the preposition?

For example, _come across_ fails this test:

> — I came across a nice restaurant downtown.  
> — #When did you come?

Here the answer happens to be syntactically well-formed, but only because there is another sense of _come_. Thus, we say that _across_ is integral to the meaning, and therefore, _come across_ is a prepositional verb.

A combination can pass the test if the preposition applies productively to add meaning, even if this part of the meaning is not paraphrased or left implicit in the question:

> — I used to go to a school across town.  
> — Why did you go there?

We deem the following to be integral:

  - attend to
  - avail oneself of
  - belong to
  - call for 'demand'
  - come from 'be born at'
  - come with 'characteristically include'
  - consist of
  - count on
  - deal in (wares)
    * [deal drugs — separate sense]
  - deal with (counterpart or problem)
  - end up with
  - fall for (hoax)
  - fend for oneself
  - get away with 'get by with'
  - keep from
  - know s.o. for s.t.
  - make up for 'compensate for; balance out'
  - put up with
  - refer to (resource)
    * [refer s.o. to 'give a recommendation or professional reference' - separate sense; destination/recipient PP optional with a direct object, similar to 'send']
  - (software) run on (platform) — stative
    * [run (software) on platform — separate sense]
  - specialize in
  - stand for
  - stick with
  - take care of
  - talk down to
  - tend to
    * TODO: care for sense? or have a tendency sense?
  - think of 'come up with'
  - turn to 'become'

Not integral—preposition can be omitted, though there may be a register difference (omitting it sounds highly colloquial):

  - settle for
  - watch out for

Not integral (possibly collocated):

  - argue with
  - ask for 'request'
  - ask to
  - beware of
  - bother with
  - buy from
  - care about
  - catch up with
  - check back with
  - check for 'examine for'
  - check on
  - come away from
  - comment on
  - compliment on
  - cope with
  - disagree with
  - enroll in
  - feel (way) about
  - go to 'attend school'
  - introduce to
  - listen to
  - look at
  - look for 'search for'
  - made for 'designed to facilitate' — stative
  - meet with 'have a meeting with'
  - nibble on
  - pay for
  - perform (work) on
  - plan on
  - present s.o. with
  - recommend to s.o.
  - reek of
  - refer s.o. to 'give a recommendation or professional reference' [see above for other sense]
  - save from
  - speak to
  - speak with
  - suck at (activity)
  - take time off of
  - talk to
  - talk with
  - treat s.o. to s.t.
  - wait for
  - work for (employer)
  - work on
  - work with
  - yell at

### Remarks on the circumstance-question test for integral prepositions

#### Relationship to question tests in the literature

[Tseng](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.70.4995&rep=rep1&type=pdf) (2000, pp. 54–60) discusses three question test formulations: one from Rauh (1993), one from Quirk (1985), and an adaptation of Quirk's, which according to Tseng comes closest to separating prototypically "lexical" ("Type A") from "functional" ("Type B") prepositions. The test is stated as follows (p. 57):

> [functional]: (i) questions with _who_, _what_ possible, and  
>  (ii) all question forms must retain preposition  
> [lexical]: all other constructions

It should be clear that our test for "integral" prepositions is very similar, but modifies condition (i) to ask about circumstantials rather than core participants (_who_/_what_). The essence, in our view, is in condition (ii): that questions must retain the preposition along with the verb. 

Our resulting category of "integral" prepositions may not exactly match Tseng's "functional" prepositions, though it appears to be close. Some difficult examples:

  - Tseng observes that his test fails for several cases, including _die of_ (_How did she die?_ is an acceptable question for _She died of pneumonia_; p. 59), which Tseng puts in the functional group. It is worth noting, though, that _die from_ would also be an acceptable paraphrase, so perhaps it is not as tied to the verb as our "integral" prepositions. We classify the similar combination _reek of_ as nonintegral.

  - Tseng includes "prevent from" as an example of a functional preposition (_He tried desperately to prevent the film **from** being released_; p. 17); this, however, would fail the criteria for functional prepositions (?_What did he try...to prevent the film from?_; _What did he try to prevent?_) and our criterion for integral prepositions (_When did he try to prevent it?_). _From_ functions similarly in _save from_, which we also deem nonintegral, and in _keep from_, which we consider integral (#_When did he try to keep the film?_). Though the _from_ has a similar semantics with all three verbs, it takes on special importance (is more "integral") when used with _keep_, which would otherwise be confused with another sense.

  - Tseng proposes a category of "Type AB" prepositions, which intuitively seem to fall somewhere in between the prototypically lexical and prototypically functional prepositions. (He argues for a two-dimensional continuum of preposition selection.) Type AB is defined as covering cases where some (perhaps abstract/metaphorical) semantic contribution of the preposition can be identified, but the preposition is nevertheless collocated with/selected by the governor. Of the 7 Type AB examples on p. 19, only _rely on_ would qualify as integral under our criterion (_Researchers rely on secondary sources_; *_Why do researchers rely?). We agree that the _on_ in _rely on_ can be understood as having a metaphorical basis, but feel the same can be said about many of Tseng's Type B examples, such as _prevent from_ and _pick on_. Our integral test avoids making explicit qualitative judgments about the preposition's meaningfulness.

#### What does it mean to be "integral"?

There are a few reasons that a preposition may be required to go with the verb such that we classify it as "integral":

1. Without the preposition, the verb would be interpreted in a different sense. This is the case for a majority of verbs in our list, including frequent/basic verbs like _come_, _keep_, _know_, _think_, and _turn_. Also _get away_, which has a literal reading but is forced into a metaphorical reading by _with_.
2. The verb syntactically requires the preposition (or some other preposition): intransitive _consist_, _refer_ (except for in linguistics jargon!).
3. The preposition forces a different order of arguments. Tseng (p. 28) gives the example of _result in_, which we would include as integral because _An error might **result in** hackers accessing the system_ conveys that "the error" is the cause, while _When might an error result?_ suggests it is the effect (result _from_ something).

#### Apparent weaknesses of our test

1. There are some combinations where the verb *optionally* selects for a particular preposition. The preposition does not modify the meaning, but there may be a register or dialect difference:
  - _plan on_: I plan on eating late. (casual) ↔ I plan to eat late.
  - _come in_ 'place, in a contest': My horse came (in) first in the race.
  - _settle for_: I'll never settle (for anything less than I deserve). (Colloquial to omit the PP.)
  - _deal with_: Sometimes you just have to deal (= make do with an unpleasant situation). We consider this a marginal slang usage, and keep _deal with_ in the integral category.

  Though we treat the prepositions in _plan on_, _come in_, and _settle for_ as nonintegral, they are presumably *collocated* (see next section).

2. The circumstance test is problematic for stative verbs. E.g.: 
  - _This product **made for** indoor use_ does not necessarily refer to a creation event; it can be construed as saying the product is _intended_ for indoor use. _Why/How was the product made?_ seems to alter the meaning of the verb.
  - _This software is **running on** Windows_ is not about an the gradual execution of the software so much as it is saying that the software uses Windows as a platform. _How is the software running?_ obscures this.

Collocated Prepositions
-----------------------

Collocation criterion: If this verb has a particular core role filled with an overt argument, it must be marked with a particular preposition. ('look for', 'look at')" (TODO: I think this is probably too vague. But it would be nice to have some criterion for what is collocated.)

### Co-participant _with_ alternations

Interestingly, there are some idiomatic combinations that license either of the patterns:

  * NP<sub>1</sub> V [with NP<sub>2</sub>]
  * NP<sub>1</sub> and NP<sub>2</sub> [V together]

We are aware of:

  * _go with_/_go together_ 'be compatible': Does the tie go with the jacket? ↔ Do the tie and jacket go together?
    - Because of this alternation, we conclude that there is a sense of _go_ that means 'match'. (WordNet [agrees](http://www.golovchenko.org/cgi-bin/wnsearch?q=go#24v).)
  * _work with_/_work together_ 'be in a working relationship with' sometimes are in alternation: I'm working with a new client on this project. ↔ A new client and I are working together on this project.
    - However: I work with a faculty advisor ↮ A faculty advisor and I work together

Idiomatic _come with_ 'be sold/provided including'—_Does this meal come with a salad?_—does *not* seem to license a _together_ paraphrase; there is a semantic asymmetry between the two entities that prevents this.

Some verbs involving two agents allow a collective subject vs. agent and _with_ co-agent alternation: I met with Joe to discuss the project ↔ Joe and I met to discuss the project. Adding _together_ would be weird as _meet_ ('engage in a meeting') already requires two agents.