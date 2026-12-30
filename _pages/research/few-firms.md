---
layout: page
permalink: /research/few-firms/
title: When a few firms speak for everyone
description: How to check an average without choosing whom to leave out
nav: false
---

<div class="research-article">
<img src="{{ '/assets/img/research/few-firms-wide.svg' | relative_url }}" alt="Firms sorted into groups, one of them holding a giant, with the middle result marked" width="900" height="400">
<div class="research-body" markdown="1">

A billionaire walks into a bar, and the average drinker becomes a millionaire. The joke is old, and so is the moral: when a few people have nearly everything, beware of averages. Economists who study innovation have the same trouble with patents. Most firms hold few. A handful hold thousands.

The usual tool for the job, known as Poisson regression, gives more weight to firms that are expected to patent more. So a finding about “firms” may really be a finding about four or five of them. Researchers know this, and check by dropping the biggest firms, or one at a time. But both checks require somebody to decide whom to throw out, and the answer can depend on the decision.

A new paper offers a check that leaves nothing to decide. It has three steps, all fixed before anyone sees a result.

The first is a head-count. How many firms, or clusters of firms, account for half of the statistical uncertainty in the estimate? In one well-known sample the answer is four, out of 2,222.

<figure class="research-chart">
<figcaption><strong>The one-percenters</strong> <span>Share of statistical uncertainty that comes from the top 1% of firms or other clusters, %, in four well-known studies</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/few-concentration-s.svg' | relative_url }}" width="358" height="265">
<img src="{{ '/assets/img/research/charts/few-concentration.svg' | relative_url }}" alt="Bar chart. Import competition 85%, stock analysts 81%, share trading 71%, bank deregulation 60%." width="704" height="270">
</picture>
<p>Source: Liu, Wang, Zhang, Zhang and Zhou</p>
</figure>

The second borrows a trick called the median of means. Shuffle the firms into groups at random. Run the same regression in each group. Then take the middle answer. A giant can spoil the group it lands in, but it cannot drag the median far. So long as the troublemakers number fewer than half the groups, it does not matter who they are, and nobody has to name them. A formula sets the number of groups, and the shuffling is repeated many times from a starting point chosen in advance.

The recipe comes with proofs. The usual estimate, the authors show, is an average of the effects in each cluster, weighted by how much statistical information the cluster carries. That is why giants dominate it. If every cluster responds alike, the usual estimate and the median of means converge on the same answer, and the price of the extra safety is modest: a standard error at most about a quarter larger, under textbook conditions. If a few clusters misbehave, the median stays within the range of the groups they did not touch, however extreme their data. The usual estimate offers no such guarantee. A single cluster can drag it anywhere.

The method has a blind spot, too, and the authors prove that as well. If large firms as a class behave differently, every group will contain its share of them, and the median will notice nothing. Hence the third step, which asks directly whether firms that were already big before the study began respond differently from the rest.

The authors try all this on four influential studies, of import competition, stock analysts, share trading and bank deregulation. Every estimate turns out to lean on a few clusters. They are seldom the very largest, and where there are several they tug in opposite directions, which is why dropping firms one by one can mislead. In the study of analysts the median of means is more than twice the original estimate, though the margin of error is wide. In two others the second step finds nothing amiss, but the third does: big patent-holders barely respond, whereas other firms respond strongly.

<figure class="research-chart">
<figcaption><strong>The giants shrug</strong> <span>Change in patents, %</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/few-size-s.svg' | relative_url }}" width="358" height="250">
<img src="{{ '/assets/img/research/charts/few-size.svg' | relative_url }}" alt="Bar chart. After bank deregulation patents rose 31% at most firms and 3% at the biggest patent-holders. An extra analyst goes with 13% more patents at most firms and 0.5% fewer at the biggest." width="704" height="240">
</picture>
<p>Biggest: top tenth of firms by patents before the study began. Lines: 95% confidence intervals. Source: Liu, Wang, Zhang, Zhang and Zhou</p>
</figure>

The check is no cure-all. With fewer than 50 or so clusters, shuffling them achieves little. But it needs only the original data and a modest amount of computing. It could be put to work wherever a few giants loom over the numbers, from trade flows to academic citations. The average is not about to go out of fashion. It could, however, do with a second opinion.

</div>
<div class="research-aside">
<p>A plain-language summary of a working paper by Pengfei Liu, Shiyu Wang, Julian Zhang, Xiaoyang Zhang and Yingying Zhou.</p>
<p><a href="{{ '/research/' | relative_url }}">All research</a></p>
</div>
</div>
