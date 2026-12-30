---
layout: page
permalink: /research/heatwaves/
title: AI unsettles power prices, but only in the heat
description: Data centers and heatwaves are each a strain on the grid. Together they are something worse
nav: false
---

<div class="research-article">
<img src="{{ '/assets/img/research/heatwave-grid-wide.svg' | relative_url }}" alt="Power lines running from pylons to a data center under a large sun" width="900" height="400">
<div class="research-body" markdown="1">

Northern Virginia has more data centers than anywhere else on Earth. It also has sticky summers. Those who worry about the electricity grid tend to fret about the two separately: so much extra demand from artificial intelligence, so much from air-conditioning. Add them up and plan accordingly.

A new paper argues that addition is the wrong sum. For most of the year a grid has power to spare, and a little more demand barely moves the price. Near the limit of its capacity, though, the same demand can send prices soaring. Heatwaves push the grid towards that limit. Data centers, which need more cooling when it is hot, push at the same moment. The two do not add. They multiply.

Testing the idea is tricky, because the power that AI will need is hard to observe until it has been switched on. So the authors turn to investors. They build an index from the shares of five technology giants, stripped of the market’s general ups and downs, as a gauge of how much AI the world expects. They then compare it with hourly electricity prices in the Virginia zone from 2017 to 2025.

On ordinary days the index says little about how wildly power prices swing. During heatwaves it says a lot: when it is one notch higher (a standard deviation, to statisticians), prices are about a fifth more volatile. In the most extreme heat the link is twice as strong. It is tightest between four and eight in the evening, when air-conditioners are humming and spare capacity is scarce. Cold spells, which strain the grid in other ways, show no such link.

<figure class="research-chart">
<figcaption><strong>Hotter means twitchier</strong> <span>Extra rise in power-price volatility when expectations for AI are one notch higher, %, by how extreme the weather is</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/heat-dose-s.svg' | relative_url }}" width="358" height="280">
<img src="{{ '/assets/img/research/charts/heat-dose.svg' | relative_url }}" alt="Dot chart. In heat the link rises from about 17% to 20% and then 41% as the definition of a heatwave gets stricter. In cold it stays close to zero." width="704" height="340">
</picture>
<p>Bars: 95% confidence intervals. One notch is one standard deviation. Virginia zone, 2017 to 2025. Source: Wang, Wang and Zhang</p>
</figure>

Could the index simply be capturing stockmarket froth? DeepSeek, a Chinese lab, supplied a useful check. In January 2025 investors took fright at its claim to have trained a clever model cheaply, which suggested that AI might need fewer chips and less power. Over two days Nvidia, a chipmaker, fell by 9% relative to the market and Eaton, which makes electrical gear for data centers, by 16%. The technology giants that put AI to use edged up. Share prices, it seems, do carry news about electricity. And it is the firms nearest to the hardware whose shares track Virginia’s hot-weather jitters most closely.

<figure class="research-chart">
<figcaption><strong>The DeepSeek shock</strong> <span>Change in share price relative to the market over two trading days from January 27th 2025, %</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/heat-shock-s.svg' | relative_url }}" width="358" height="235">
<img src="{{ '/assets/img/research/charts/heat-shock.svg' | relative_url }}" alt="Bar chart. Nvidia fell 8.7% and Eaton 15.8%. Technology giants rose 1.7%, consumer staples 1.6% and health care 2.3%." width="704" height="250">
</picture>
<p>Source: Wang, Wang and Zhang</p>
</figure>

The authors are careful to call this an association. They cannot switch data centers off to see what happens. But the lesson for planners is uncomfortable. A grid that looks safe on average may not be safe on a sweltering evening in July, and both AI and hot weather are on the rise. The same goes for the fast-growing, and often steamy, data-center hubs of Asia.

</div>
<div class="research-aside">
<p>A plain-language summary of a working paper by Yiting Wang, Shiyu Wang and Julian Zhang.</p>
<p><a href="{{ '/research/' | relative_url }}">All research</a></p>
</div>
</div>
