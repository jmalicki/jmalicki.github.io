+++
date = '2026-12-02'
draft = true
title = 'When Code Is Cheaper Than the Meeting'
description = 'When the cost of implementation falls, the mix of planning, prototyping, and review deserves another look.'
tags = ['ai', 'software-engineering', 'productivity', 'economic-history']
categories = ['technology']
+++

“You can see the computer age everywhere but in the productivity statistics.” Robert Solow wrote that in 1987, reviewing
a book about programmable automation. Its authors saw a revolution in manufacturing. Solow wanted to know why productivity
growth had slowed even in Japan, one of their industrial success stories. [Solow, “We’d Better Watch Out,” p. 36][solow]

I’d ask a version of his question at an engineering review. A developer shows us a feature that used to take a week to
build and now takes an afternoon. **How much sooner can a customer use it?**

There’s an economic principle behind the question. When several combinations of inputs can produce the same result,
the least costly combination depends on their relative prices. When one input gets cheaper, it pays to reconsider the
mix. Software teams make this trade every time they decide how to resolve an uncertain requirement. If a prototype takes
a month, a few hours spent talking through the alternatives can be cheap. If it takes an afternoon, those same people
might learn more by trying two versions. The team still needs the customer’s attention. What changed is what it can
put in front of them while it has that attention. [OpenStax, *Principles of Microeconomics*,
§7.5][input-costs]

## The operator who kept the machine running

In “Beyond Computation,” Erik Brynjolfsson and Lorin Hitt describe a medical-products manufacturer they call MacroMed.
The company bought flexible machines so it could fill a wider variety of orders. One operator explained that good
productivity meant avoiding stops for changeovers. Under the old system, switching products was expensive and workers
were paid by the piece. Long runs made sense. The new equipment made changeovers cheap, yet the operator kept the
machine running, and unfinished inventory piled up. [Brynjolfsson and Hitt, pp. 26–27][macromed]

The machinery showed up on an invoice. Learning how to run a different factory took another kind of investment.
Operators needed authority to schedule the machines and responsibility for the quality of what came off the line.
A customer who got the right product on time gained something a count of pieces per shift would miss. Brynjolfsson
and Hitt argued that these changes in how firms worked, and in what they could offer customers, helped explain the gap
Solow had observed. [“Beyond Computation,” *Journal of Economic Perspectives*][beyond]

Economists Paul Milgrom and John Roberts explain why one price change can travel so far through a factory. When shorter
runs become economical, timely information about orders becomes more valuable: someone needs to know which product
to run next. The two investments *complement* each other. Software has the same possibility. A cheap prototype can
replace a round of written specifications **and make time with a customer more valuable**. An engineering leader who
responds by cutting every kind of conversation could cut the one that now pays best.
[Milgrom and Roberts, *The Economics of Modern Manufacturing*, pp. 513–515][complements]

I recognize the operator’s rule in the habit of keeping a backlog full of specified tickets so no engineer ever waits
for work. It protects a scarce resource. Once implementation gets cheaper, that backlog can feed a different queue.
In a 2026 working paper using records from 655 firms, Fiona Chen and James Stratton found that after firms adopted
coding agents, pull requests waited longer for review and spent longer in review. Firms chose when to adopt, and a
merged change still tells us little about what a customer gained. But if a team is looking for the week its coding
assistant saved, the review queue is a good place to start. [Chen and Stratton, November 2026 working paper][review]

## Which meeting could a prototype replace?

More prototypes can also mean more indecision. Sebastian Fixson and Tucker Marion compared two hand-tool projects run
by the same manager at the same design firm. The later team used computer-aided design more heavily. It spent less on
prototypes and less on development overall, yet took **31 weeks to finish, compared with 28** for the earlier project.
The authors describe a team moving into detailed design early and continuing to make inexpensive revisions late. A
cheaper edit was a real saving. It also made it easier to defer the decision to stop editing.
[Fixson and Marion, *Journal of Product Innovation Management*, pp. 145–150][cad]

That leaves engineering leaders with a choice about how to use the afternoon. Daron Acemoglu and Simon Johnson ask
whose capabilities a technology expands. AI can take over an existing task. It can also give someone with relevant
expertise the means to do work that used to be out of reach. In a product team, that choice is partly a management
decision. Who gets to try an idea, who sees what happens, and who can act on the result?
[Acemoglu and Johnson, “Rebalancing AI”][rebalance] · [Acemoglu, Autor, and Johnson, “Building Pro-Worker AI”][worker]

Imagine a customer import fails on row 800. A support agent has to recover it. The product manager knows these failures
drive support calls. The engineer knows that retrying the whole file could duplicate 799 records. The team usually
chooses the interaction at a weekly design sign-off. I’d replace that sign-off for this decision.

Give the PM and engineer an afternoon with a copy of a failed file. Have the agent try two disposable recovery screens.
One retries the whole file. The other lets the agent repair failed rows. Suppose they leave both screens to check a
second system before clicking *Retry*. That tells the team
something a vote on the two designs would have missed. The agent needs to see which rows already went through.
The PM can revise the interaction to show exactly what a retry will touch. The engineer now has a concrete property to
test in production code: retrying the import must leave those 799 records intact.

This only saves a handoff if the product and engineering leads agree in advance that the pair can settle the interaction
there. The PM owns the product choice within the agreed scope. The engineer owns proving the retry is safe. If a change
would put another team on call for failed imports, bring that team into the decision. No prototype can volunteer
somebody else for the pager.

I’d try this on comparable features with the same AI tools. Count the PM’s, engineer’s, and support agent’s hours,
including time spent on prototypes that get thrown away. Separately, count the days from the first report to a safe
release. Then look at what happens on the next failed import. Can the agent recover it without duplicating records or
opening another support case? That is an answer to Solow’s question a customer could recognize.

[solow]: https://www.standupeconomist.com/pdf/misc/solow-computer-productivity.pdf
[input-costs]: https://openstax.org/books/principles-microeconomics-3e/pages/7-5-costs-in-the-long-run
[macromed]: https://www.iecon.net/wp-content/uploads/2015/01/jep-as-published.pdf#page=4
[beyond]: https://doi.org/10.1257/jep.14.4.23
[complements]: https://www.gsb.stanford.edu/faculty-research/publications/economics-modern-manufacturing-technology-strategy-organization
[review]: https://fion.ac/jellyfish.pdf
[cad]: https://doi.org/10.1111/j.1540-5885.2012.00959.x
[rebalance]: https://www.imf.org/en/publications/fandd/issues/2023/12/rebalancing-ai-acemoglu-johnson
[worker]: https://www.nber.org/papers/w34854
