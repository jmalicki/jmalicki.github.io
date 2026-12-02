+++
date = '2026-12-02'
draft = true
title = 'When Code Is Cheaper Than the Meeting'
description = 'What the computer productivity paradox can teach engineering leaders about prototypes, handoffs, and who gets to decide what ships.'
tags = ['ai', 'software-engineering', 'productivity', 'economic-history']
categories = ['technology']
+++

In 1987, Robert Solow was reading a book whose authors believed programmable automation had transformed manufacturing. He had a question for them. If the change was so profound, why had productivity growth slowed even in Japan, one of their industrial success stories? “You can see the computer age everywhere but in the productivity statistics.” [Solow, “We’d Better Watch Out,” *The New York Times Book Review*, July 12, 1987, p. 36](https://www.standupeconomist.com/pdf/misc/solow-computer-productivity.pdf)

There’s a version of Solow’s question I’d like to ask at an engineering review. A developer shows us something that used to take a week to build and now takes an afternoon. I believe the demo. **On what day does the customer get a better product?** To answer that, we’d have to know what happened during the rest of the week.

## The operator who kept the machine running

In their 2000 paper “Beyond Computation,” Erik Brynjolfsson and Lorin Hitt describe a medical-products manufacturer they call MacroMed. Its managers wanted to fill a wider variety of orders, so they bought machines that could switch cheaply between products. An operator explained to the researchers that the secret to productivity was to avoid stopping a machine for a changeover. You can see where that rule came from. Changeovers had been expensive. Workers had been paid by the piece. The operator knew how to get a lot of pieces out of a shift. With the new machines, the same habit produced piles of unfinished inventory. [Brynjolfsson and Hitt, “Beyond Computation,” pp. 26–27](https://www.iecon.net/wp-content/uploads/2015/01/jep-as-published.pdf#page=4)

The equipment was the purchase the company could put on an invoice. The harder investment was changing who scheduled the machines, who owned quality, and what counted as a good shift. Brynjolfsson and Hitt argued that this kind of work helps explain why firms could find value in computers before the gains became obvious in national statistics. There was another measurement problem, too. Customers might value getting the particular product they ordered, on time, even if the factory made the same number of pieces. [Brynjolfsson and Hitt, *Journal of Economic Perspectives*](https://doi.org/10.1257/jep.14.4.23)

I think software has its own version of keeping the machine running. A product manager works ahead so there’s always a queue of specified tickets. Engineers estimate them. An engineering manager makes sure nobody is blocked. When a wrong guess costs a month of implementation, spending a few days on alignment can be a bargain. But suppose the PM and an engineer can now try two versions with a customer before the next refinement meeting. What, exactly, are we protecting by keeping that meeting on the critical path?

## What a cheap prototype is for

Mechanical engineers have already run one version of this experiment. Sebastian Fixson and Tucker Marion compared two hand-tool projects at the same design firm under the same project manager. The later team used computer-aided design much more extensively. It spent substantially less on prototypes. It also took **31 weeks to finish, compared with 28** on the earlier project. The researchers traced how the team moved quickly into detailed design and how easy digital edits kept revisions going late in the project. Two projects can’t tell us the average return on CAD. They can show how a prototype gets cheaper while the decision it was supposed to settle stays open. [Fixson and Marion, *Journal of Product Innovation Management*, pp. 145–150](https://sebastianfixson.com/wp-content/uploads/2021/04/19-FixsonandMarion2012-JPIM-onBackloading.pdf)

Software teams have a reason to take that possibility seriously. In a November 2026 working paper covering 655 firms, Fiona Chen and James Stratton found that after firms adopted AI coding tools, code activity rose more than completed work recorded in Jira. Pull requests waited longer for a reviewer and spent longer in review. Firms chose when to adopt, and a closed issue is an imperfect measure of what a customer received. Still, the study points to a specific place to look for the afternoon a coding assistant saved: somebody else’s queue. [Chen and Stratton, “Artificial Intelligence in the Firm,” November 2026 working paper](https://fion.ac/jellyfish.pdf)

Daron Acemoglu and Simon Johnson ask a question about AI that I find useful here. Which human capabilities do we want to expand? A company can deploy a tool to perform part of an existing job, or use it to give people work they previously lacked the means or authority to do. The choice affects whose expertise becomes more valuable. In software, a PM who can generate a polished specification in an hour has accelerated one step. A support agent who can try a proposed feature while the PM and engineer still have time to change their minds has gained a say in the product. Somebody has to arrange for that second thing to happen. [Acemoglu and Johnson, “Rebalancing AI”](https://www.imf.org/en/publications/fandd/issues/2023/12/rebalancing-ai-acemoglu-johnson) · [Acemoglu, Autor, and Johnson, “Building Pro-Worker Artificial Intelligence”](https://www.nber.org/papers/w34854)

## One meeting I’d replace

Imagine a support agent facing a customer import that failed on row 800. The product team is debating two designs. Should the agent retry the entire file, or repair the failed rows? The PM knows this problem drives support calls. The engineer knows a retry could duplicate the 799 records that succeeded. They could spend a week passing those facts back and forth in a ticket and still have an unanswered question: **what does the agent need to see before they trust the retry button?**

I’d give the PM and engineer an afternoon with a disposable prototype, a representative file, and the agent who handles these calls. Let the agent attempt the recovery. If they stop to check which records have already been written, the team has learned something precise enough to build and test. The PM can decide which recovery experience is worth funding. The engineer can specify the guarantee the production system must provide. The engineering manager’s contribution is to give them authority to make the decision there and take the subsequent sign-off meeting off the calendar. If another team must own recovery failures at 2 a.m., get that team into the decision. No amount of prototyping can volunteer somebody else for the pager.

I’d try this on a handful of comparable product decisions. Count everyone’s time, including the support agent’s. Follow each change through release. Can customers recover their imports? Did the team reach that result sooner? How often did a decision have to be reopened? If the only visible changes are more demos and a longer review queue, the skeptics have a point.

The operator at MacroMed had learned a sensible rule for a machine the factory no longer owned. Engineering leaders owe their teams the same examination of the rules we taught them. When code gets cheap enough to try an idea before the next meeting, let the people who know the problem try it. Then give them a decision they can actually make.
