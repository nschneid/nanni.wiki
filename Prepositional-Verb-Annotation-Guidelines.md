New Guidelines for Annotating Prepositional Verbs
=================================================

Nathan Schneider  
Meredith Green  
July 11, 2015

When it comes to determining what qualifies as a multiword expression (MWE), verb+preposition combinations are notoriously difficult. We focus here on __prepositional verbs__ like _come across_.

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