+++
date = '2026-12-02'
draft = false
title = 'Code Got Cheap, and We Still Work Like It’s Expensive'
description = 'With earlier technological revolutions like electricity and early office computing, measured business productivity lagged until companies changed habits outside the technology itself. Nobody knows what AI workflows will look like yet, which is why teams should start experimenting.'
tags = ['ai', 'software-engineering', 'productivity', 'economic-history']
categories = ['Engineering Practice', 'Economics']
toc = false
+++

[Plenty][metr] [of][nolan] [experienced][drew] [engineers][mitchell] find day-to-day work with AI coding agents
grating, even when the code comes out fine. Instead of fitting into the rhythm we spent years honing, current agents
want to [write][codex-agent] [whole][copilot-agent] [features][claude-code] in one pass, run commands on their own, and
cut straight across steps we used to do in a deliberate order. If you try to slot them into your old workflow, you
spend your day [watching][emschwartz] a terminal and [reviewing][lucumr] [someone][charity] else’s diffs instead of
actually building. Some of that is rough edges in young tools. Most of the discomfort comes from something we can fix,
though, because writing working code [got][peng] [much][paradis] [cheaper][cui] while we are still running workflows
built for a world where code was scarce and expensive.

Almost everything we treat as sound software engineering practice was designed around the [high][boehm]
[cost][mcconnell-rd] of [changing][mcconnell-cc] [code][fowler-beck]. When writing and debugging working software was
the slowest, costliest part of the job, we built layers of process to protect engineering hours. We wrote [detailed
specs][cusumano] up front, kept deep queues of scoped Jira tickets ready [so no developer ever sat idle][reinertsen],
planned changes file by file before writing a line, and required review sign-off before starting. In economics, when
one resource gets dramatically cheaper relative to everything around it, the sensible way to combine what you have
changes too. Engineers and engineering managers should put that idea at the center of how they think about their work
today.

Software tools [change][brooks-silver-bullet] every few years without upending how teams run, yet watching agents jump
from toy snippets to [completing][swebench] [multi-hour][metr-horizon] [engineering][dora-2025] [tasks][so-survey]
across most of the industry makes this look less like a normal tooling cycle and more like those rare moments when a
core cost collapses. Nobody knows yet what post-AI software development will look like, and anyone claiming to have a
finished rule book in 2026 is guessing. Still, if you care about the craft of software engineering, more than a century
of hard evidence from earlier technological revolutions like factory electrification and early office computing makes
this an exciting problem to work on. Early adopters in those transitions saw impressive local wins right away, yet
measured company-wide productivity barely moved for years until organizations changed surrounding habits like handoffs,
incentives, and who got to make decisions, even though that is usually where most of the gains come from.

## What earlier revolutions had to unlearn

As computers spread through offices in the 1980s, the Nobel Prize-winning economist [Robert Solow][solow-wiki] [observed
in 1987][solow], “You can see the computer age everywhere but in the productivity statistics.” Solow’s line is still
quoted as a warning about tech hype, usually without what happened next. Productivity growth in the U.S. *did* [take off
in the late 1990s][oliner-sichel], once companies stopped treating computers like faster typewriters and started
redesigning work around them. When economists examined IT spending [across 527 large U.S. firms][five-years], the
productivity return turned out to be up to five times larger over five-to-seven-year windows than in the first year,
and [companion firm-level studies][bresnahan] showed those gains clustering in organizations that paired new software
with redesigned workflows and pushed decisions down to teams.

My favorite example comes from [a 1990s study inside a major U.S. bank][bank] that measured the workflow change and the
software separately. Before digital check imaging was even turned on, the bank reorganized its back office so one clerk
owned all the exceptions on an account instead of handing stop-payments and overdrafts across separate specialists.
Staffing for 65,000 daily exceptions dropped from 650 people to 530 while clerks were still working from paper checks,
and then fell to 470 once the imaging software was in place.

Eighty years earlier, [factory electrification][david] ran into the same inertia. Plant owners took out their central
steam engine, bolted a large electric motor onto the same overhead drive shaft, and left every belt, pulley, and
workstation in place. Across U.S. manufacturing as a whole, it took roughly a generation to remove the overhead
shafting, put small motors on individual machines, and lay out floors around material flow, changes that helped power
the 1920s productivity boom. Yet [county-by-industry data from 1890 to 1940][fiszbein] shows that power-hungry
industries near new hydroelectric plants where firms invested and reorganized quickly captured large productivity gains
without waiting twenty years for the national average to move.

Whenever new tools disappoint at first, you can usually trace it back to smart people faithfully enforcing a rule built
for yesterday’s constraint. When computer-controlled machinery entered manufacturing in the 1990s, researchers visiting
[one medical-products plant][macromed] met an operator who still refused to stop his flexible new machine for
changeovers because old piece-rate pay had rewarded long uninterrupted batches, leaving piles of unfinished inventory on
the floor. Software teams do their own version of keeping the machine running whenever they measure health by a full
Jira backlog and how many pull requests developers open. That pattern already shows up in [a November 2026 study of 655
firms][review], where adopting coding agents drove code volume up faster than finished tickets while pull requests drew
more revision rounds and took roughly half again as long to merge, even at firms using automated review bots. Companies
decided for themselves when to adopt, so it isn’t a controlled trial, yet anyone working on a busy repo right now
recognizes that bottleneck immediately.

Cheap edits can even lengthen schedules when teams don’t rethink how they commit to decisions. As computer-aided design
spread through mechanical engineering in the 2000s, researchers [comparing two hand-tool projects][cad] run by the same
manager at the same firm a few years apart found that heavier CAD adoption cut spending on physical prototypes while
extending the schedule from 28 weeks and 1,066 hours to 31 weeks and 1,150 hours. Because digital revisions felt nearly
free, engineers started on detailed part geometry too early and kept reopening choices late in the project.

## Experimenting with how we build

None of that history gives us a blueprint for how a software team should work in 2028, any more than an industrial
engineer in 1905 could have sketched the 1925 assembly floor from first principles. Time will tell which of our current
practices hold up and which ones look like overhead line shafts in hindsight, so the most useful thing to do now is
experiment with our working habits based on what got cheap and what stayed scarce.

Once you look at daily engineering work through relative costs, you notice habits everywhere that only made sense
because writing code by hand took days. Stepping through an implementation file by file in your head before writing a
line was great discipline when a dead end cost half a week. Bring that same habit to a coding agent, prompting it one
helper function at a time and watching every line stream onto your screen, and you end up spending your best energy
supervising the cheapest part of the job. You get much better work out of these models, and enjoy the day more, when
you put your judgment into [deciding up front][harness-eng] how you will [prove][willison-verify] the change works
against real data, and then let the agent [find its own route][feedback-loopable] to making those [checks
pass][claude-best-practices].

[Throwing code away][brooks-throwaway] takes a similar shift in habits. When a working prototype took two weeks to
build, deleting it felt wasteful, so teams either argued in docs for days to avoid building the wrong thing or tried to
clean up a messy prototype and ship it. When a rough working version [takes an hour][antirez], we can afford to [build
two competing sketches][parallel-design], put both in front of a user to see where they hesitate, and then delete both
branches before writing the real thing cleanly. [Treating quick drafts][willison-patterns] as
[disposable][honeycomb-disposable] is how we get fast feedback without falling into the 31-week CAD trap of trying to
turn exploratory code into production software.

Pre-build checkpoints like [RFC sign-offs][calcado-rfc], grooming approvals, and weekly design reviews were rational
when *starting* was expensive, because letting two people pursue a flawed idea wasted a month of engineering time. When
trying an idea with a user takes an afternoon, demanding permission before anyone can experiment falls into the trap
[Jeff Bezos][bezos-wiki] described in his [2015 shareholder letter][bezos-doors], where organizations apply heavy
“one-way door” approval processes to reversible “two-way door” choices and quietly kill experimentation. Even before
coding agents arrived, [Nicole Forsgren][forsgren-wiki], [Jez Humble][humble-wiki], and [Gene Kim][genekim-wiki] showed
in their [DORA research][dora-approvals] that heavyweight external approval gates slowed delivery without improving
production stability.

Careful code review is one of the steps that stayed expensive, since human reviewers [lose effectiveness][bosu] quickly
on [large, mixed diffs][tangled]. Tying human sign-offs and deep review to blast radius instead (shared database
schemas, public APIs, security boundaries, or anything that could wake another team up at 2 a.m.) matches what
Thoughtworks CTO Rachel Laycock [has argued][laycock-cr] as AI drives code volume up, reserving scarce human scrutiny
for high-consequence changes rather than inspecting every diff the same way. It also echoes the [custom-chip design
toolkits][von-hippel] MIT’s [Eric von Hippel][von-hippel-wiki] and Ralph Katz studied, which gave engineers freedom to
iterate locally inside safe design rules without volunteering somebody else for the pager.

Across [U.S. and European manufacturers in the 1990s and 2000s][bloom], giving shop-floor workers CAD/CAM tools to
solve production problems themselves came with greater local autonomy, whereas rolling out enterprise data networks to
route questions up to a manager concentrated decisions at the top.

That choice also shapes whether a new technology shrinks a team or grows it. When an organization only uses a cheaper
tool to handle the same fixed workload with fewer people, like that 1990s bank back office processing a fixed volume of
paper check exceptions, headcount drops and the upside is limited. In retail bank branches over those same decades, a
labor version of the [Jevons paradox][jevons] played out. ATMs cut the tellers needed to run an urban branch from 20 to
13, and banks used lower branch costs alongside deregulation to open 43 percent more urban locations and shift branch
staff into relationship and advisory work, [increasing total U.S. teller employment][autor-jep] from 1980 through 2010.

Companies that use new tools to improve their products tend to grow their teams too. Across [nearly two thousand Spanish
manufacturers tracked over 27 years][koch], factories that adopted robotics expanded output by roughly a quarter within
four years and grew their own headcount by about 10 percent while non-adopting rivals lost share and shrank, and
[Canadian firm records][dixon] showed employment growing at firms that used automation to improve product quality and
reduce routine management monitoring rather than simply cut payroll. Early AI evidence points in the same direction,
with [a 2026 randomized trial of 515 startups][insead] finding that among companies given identical AI tools and
training, the ones pushed to rethink how product, sales, and engineering worked together were 11 percentage points more
likely to win paying customers.

We are still very early in figuring out how to build software alongside these models, and to me that is a reason to
experiment now rather than hold on to pre-AI routines out of habit. Pick one handoff or pre-build approval on your team
that assumed code was expensive, run a real change without it, ignore raw pull request counts, and see whether it ships
cleanly to a customer faster. Earlier generations took years to see their new tools show up in productivity numbers
because changing habits is harder than buying hardware, and the teams willing to experiment first are the ones who
define the new craft.

---

*I wrote this post with [Gemini 4 Carbon][gemini], using the model like a reporter for source research and rough
drafts while acting as a hands-on editor over the argument, structure, cuts, and voice. More on [how I
write](/how-i-write/).*

[metr]: https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
[nolan]: https://nolanlawson.com/2026/02/07/we-mourn-our-craft/
[drew]: https://drewdevault.com/2026/01/29/2026-01-29-Cult-of-TDD-and-LLMs.html
[mitchell]: https://mitchellh.com/writing/my-ai-adoption-journey
[codex-agent]: https://openai.com/index/introducing-codex/
[copilot-agent]: https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/
[claude-code]: https://anthropic.com/claude-code
[emschwartz]: https://emschwartz.me/notes-from-the-ai-coding-transition/
[lucumr]: https://lucumr.pocoo.org/2025/6/12/agentic-coding/
[charity]: https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html
[peng]: https://arxiv.org/abs/2302.06590
[paradis]: https://arxiv.org/abs/2410.12944
[cui]: https://www.microsoft.com/en-us/research/publication/the-effects-of-generative-ai-on-high-skilled-work-evidence-from-three-field-experiments-with-software-developers/
[boehm]: https://archive.org/details/softwareengineer0000boeh
[mcconnell-rd]: https://www.microsoftpressstore.com/store/rapid-development-taming-wild-software-schedules-9781556159008
[mcconnell-cc]: https://www.microsoftpressstore.com/store/code-complete-9780735619678
[fowler-beck]: https://www.martinfowler.com/articles/designDead.html
[cusumano]: https://archive.org/details/microsoftsecrets00cusu
[reinertsen]: https://hbr.org/2012/05/six-myths-of-product-development
[brooks-silver-bullet]: https://worrydream.com/refs/Brooks_1986_-_No_Silver_Bullet.pdf
[swebench]: https://hai.stanford.edu/ai-index/2025-ai-index-report
[metr-horizon]: https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/
[dora-2025]: https://dora.dev/research/2025/dora-report/
[so-survey]: https://survey.stackoverflow.co/2025/ai/
[solow-wiki]: https://en.wikipedia.org/wiki/Robert_Solow
[solow]: https://www.standupeconomist.com/pdf/misc/solow-computer-productivity.pdf
[oliner-sichel]: https://www.federalreserve.gov/pubs/feds/2000/200020/200020pap.pdf
[five-years]: https://ideas.repec.org/a/tpr/restat/v85y2003i4p793-808.html
[bresnahan]: https://www.nber.org/papers/w7136
[bank]: https://economics.mit.edu/sites/default/files/publications/upstairs%20downstairs%202002.pdf
[david]: https://gwern.net/doc/economics/automation/1990-david.pdf
[fiszbein]: https://www.nber.org/papers/w28076
[macromed]: https://ideas.repec.org/a/aea/jecper/v14y2000i4p23-48.html
[review]: https://fion.ac/jellyfish.pdf
[cad]: https://sebastianfixson.com/wp-content/uploads/2021/04/19-FixsonandMarion2012-JPIM-onBackloading.pdf
[harness-eng]: https://openai.com/index/harness-engineering/
[willison-verify]: https://simonwillison.net/guides/agentic-engineering-patterns/agentic-manual-testing/
[feedback-loopable]: https://ampcode.com/notes/feedback-loopable
[claude-best-practices]: https://code.claude.com/docs/en/best-practices
[brooks-throwaway]: https://wiki.c2.com/?PlanToThrowOneAway
[antirez]: https://antirez.com/news/158
[parallel-design]: https://www.nngroup.com/articles/parallel-design/
[willison-patterns]: https://simonwillison.net/guides/agentic-engineering-patterns/
[honeycomb-disposable]: https://www.honeycomb.io/blog/disposable-code-is-here-to-stay
[calcado-rfc]: https://philcalcado.com/2018/11/19/a_structured_rfc_process.html
[bezos-wiki]: https://en.wikipedia.org/wiki/Jeff_Bezos
[bezos-doors]: https://s2.q4cdn.com/299287126/files/doc_financials/annual/2015-Letter-to-Shareholders.PDF
[forsgren-wiki]: https://en.wikipedia.org/wiki/Nicole_Forsgren
[humble-wiki]: https://continuousdelivery.com/about/
[genekim-wiki]: https://en.wikipedia.org/wiki/Gene_Kim
[dora-approvals]: https://dora.dev/capabilities/streamlining-change-approval/
[bosu]: https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/bosu2015useful.pdf
[tangled]: https://www.microsoft.com/en-us/research/publication/how-do-software-engineers-understand-code-changes-an-exploratory-study-in-industry/
[laycock-cr]: https://martinfowler.com/rachels-ramblings/code-review.html
[von-hippel]: https://dspace.mit.edu/handle/1721.1/127249
[von-hippel-wiki]: https://en.wikipedia.org/wiki/Eric_von_Hippel
[bloom]: https://www.nber.org/papers/w14975
[jevons]: https://en.wikipedia.org/wiki/Jevons_paradox
[autor-jep]: https://ideas.repec.org/a/aea/jecper/v29y2015i3p3-30.html
[koch]: https://www.ifo.de/DocDL/cesifo1_wp7608.pdf
[dixon]: https://ideas.repec.org/a/inm/ormnsc/v67y2021i9p5586-5605.html
[insead]: https://sites.insead.edu/facultyresearch/research/doc.cfm?did=75343
[gemini]: https://deepmind.google/models/model-cards/gemini-4-carbon/
