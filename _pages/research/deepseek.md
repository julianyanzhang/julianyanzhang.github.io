---
layout: page
permalink: /research/deepseek/
title: After a crash in China’s markets, DeepSeek stumbles
description: An AI service’s bad days say something about the trading firm next door
nav: false
---

<div class="research-article">
<img src="{{ '/assets/img/research/shared-chip-wide.svg' | relative_url }}" alt="A computer chip wired to chat bubbles on one side and a falling price chart on the other" width="900" height="400">
<div class="research-body" markdown="1">

When a chatbot goes down, its users blame the engineers, or one another for asking too much of it. Few would think to check the stockmarket. In the case of DeepSeek, China’s best-known artificial-intelligence lab, perhaps they should.

DeepSeek has an unusual sibling. It was spun off in 2023 from High-Flyer, a quantitative hedge fund, along with the computing hardware the fund had built. The two share a founder. Trading models and chatbots both have an appetite for the same chips. What neither firm discloses is how those chips are divided, or who gives way when both want them at once.

In a new paper we look for the answer in public. DeepSeek runs a status page that records each time its service slows or fails. We lined up 107 such incidents, from May 2024 to October 2026, with the 29 worst days in China’s stock-index futures.

On the day of a crash, nothing much happens to the chatbot. Nor in the four trading days that follow. Then, on the fifth, it wobbles. DeepSeek had an incident on 46% of those days, twice the rate on comparable ones. By the sixth, all is normal again.

<figure class="research-chart">
<figcaption><strong>Give it five days</strong> <span>DeepSeek, share of days with an incident, %, by trading day. Day 0 is the fifth trading day after a crash in China’s stock-index futures</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/deepseek-days-s.svg' | relative_url }}" width="358" height="270">
<img src="{{ '/assets/img/research/charts/deepseek-days.svg' | relative_url }}" alt="Column chart. DeepSeek had an incident on 46% of fifth days after a crash, against 23% of comparable days. No other day stands out as much." width="704" height="350">
</picture>
<p>Black lines: average for comparable days without a crash. Source: our paper</p>
</figure>

Why the fifth? For years China’s private funds had five working days to report changes to a fund, such as a new stop-loss line. The rule was replaced in 2023, but habits outlive rules. If funds still finish rebuilding their models after a crash on that timetable, their hunger for computing power should peak just then. The market offers a hint that they do: its jitters, too, end abruptly on day five.

Other explanations fit less well. Anxious investors pestering the chatbot would do so on the day of the crash, not a week later, and big rallies, which are just as newsworthy, have no such effect. Nor does the calendar of DeepSeek’s product launches explain it. Kimi, a rival chatbot with no known ties to a trading firm, shows no fifth-day trouble at all.

<figure class="research-chart">
<figcaption><strong>Not a problem for Kimi</strong> <span>Share of trading days with an incident, %, April 2025 to October 2026</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/deepseek-kimi-s.svg' | relative_url }}" width="358" height="200">
<img src="{{ '/assets/img/research/charts/deepseek-kimi.svg' | relative_url }}" alt="Bar chart. DeepSeek: 16% of all days, 53% of fifth days after a crash. Kimi: 18% and 5%." width="704" height="210">
</picture>
<p>Kimi: incidents affecting its AI models. Source: our paper</p>
</figure>

The evidence is circumstantial. Nobody outside the two firms can see the chips being reassigned, and 29 crashes is a modest number. But the pattern matters beyond one company. Scholars have begun to treat AI outages as random accidents, handy for natural experiments. Some may not be so random. Regulators who track shared funding and shared clearing-houses may want to add shared computers to the list. And users of a free chatbot might like to know what else its machines are for.

</div>
<div class="research-aside">
<p class="research-note">Fang, W., Wang, S., &amp; Zhang, Y. J. (2026). Working paper.</p>
<p><a href="{{ '/research/' | relative_url }}">All research</a></p>
</div>
</div>
