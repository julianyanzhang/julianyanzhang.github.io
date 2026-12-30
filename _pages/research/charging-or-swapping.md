---
layout: page
permalink: /research/charging-or-swapping/
title: Charge the car, or swap the battery?
description: The answer depends less on the technology than on how much drivers mind waiting
nav: false
---

<div class="research-article">
<img src="{{ '/assets/img/research/charge-or-swap-wide.svg' | relative_url }}" alt="Left, a car waiting at a charger; right, a car in a swapping bay with a fresh battery below" width="900" height="400">
<div class="research-body" markdown="1">

There are two ways to refill an electric car in public. One is to plug it in and find something else to do for an hour or so. The other is to drive into a bay where a machine removes the flat battery and slots in a fresh one, a matter of minutes. China has bet on both. Which should a city build?

Enthusiasts for swapping say speed is priceless. Enthusiasts for charging retort that slow is fine if there is a plug on every corner: what drivers lose at the charger, they save on the journey. Our new paper finds that both are right, though not about the same drivers.

We work out an exchange rate between the two technologies: how many well-placed chargers it takes to serve as many drivers as one well-placed swapping station. We then simulate networks of 300 stations in 46 Chinese cities, using real populations and driving times, and shift the mix from equal numbers of each to ten chargers for every swapping station.

If drivers are relaxed about time, the mix hardly matters. Even the network dominated by chargers serves only about 1% fewer of them, and a swapping station is worth a few chargers at most. If drivers are moderately impatient, the loss is a third. If they are in a real hurry it is 60%, and a single swapping station is worth dozens of chargers, sometimes hundreds.

<figure class="research-chart">
<figcaption><strong>Hurry up</strong> <span>Drivers lost when chargers replace swapping stations, %, average of 46 Chinese cities</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/charging-loss-s.svg' | relative_url }}" width="358" height="290">
<img src="{{ '/assets/img/research/charts/charging-loss.svg' | relative_url }}" alt="Line chart. With ten chargers per swapping station the loss is 1% if drivers are relaxed, 33% if they are moderately impatient and 60% if they are in a real hurry." width="704" height="340">
</picture>
<p>Compared with a network split evenly between the two. Each has 300 stations. Source: our paper</p>
</figure>

<figure class="research-chart">
<figcaption><strong>The exchange rate</strong> <span>Number of chargers that one swapping station is worth</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/charging-exchange-s.svg' | relative_url }}" width="358" height="215">
<img src="{{ '/assets/img/research/charts/charging-exchange.svg' | relative_url }}" alt="Range chart on a logarithmic scale. A swapping station is worth about 1.7 chargers in the typical city if drivers are relaxed, 7 if moderately impatient and 66 if in a real hurry." width="704" height="200">
</picture>
<p>Source: our paper</p>
</figure>

A map shows what is at stake. Cut Suzhou, a city of 13m people, into squares three kilometers across and place 300 stations by the same rules. If half of them swap batteries, they serve 53% of drivers in a real hurry. With ten chargers for every swapping station they serve only 24%, and service fades quickly outside the center.

<figure class="research-chart">
<figcaption><strong>Suzhou, square by square</strong> <span>Share of hurried drivers served by 300 stations, in squares of 3 km by 3 km</span></figcaption>
<picture>
<source media="(max-width: 600px)" srcset="{{ '/assets/img/research/charts/charging-suzhou-s.svg' | relative_url }}" width="358" height="300">
<img src="{{ '/assets/img/research/charts/charging-suzhou.svg' | relative_url }}" alt="Two grid maps of Suzhou. With half swapping stations, service spreads across the center and reaches the northern and southern towns. With ten chargers per swapping station, only the center is served well." width="704" height="452">
</picture>
<p>An illustration for this article: our model run with the 2020 census and straight-line distances. The paper uses road travel times. Sources: National Bureau of Statistics; our calculations</p>
</figure>

Behind this lies a tipping-point. A bigger city puts more people within a longer drive of each station. When drivers are patient, those distant customers count, and next to a long drive the extra wait at a charger looks trivial. When they are not, only the people around the corner matter. They are close already, so building nearer to them achieves little. Only speed will do.

Geography matters, too, because people do not spread themselves evenly. When drivers are moderately impatient, a swapping station in every one of the 46 cities is worth more chargers than it would be in a tidy, evenly peopled city of the same size, because of where residents live and how the roads run.

Our sums come with caveats. They describe daytime charging in public, not cars plugged in at home overnight. And if stations are so busy that queues form, swapping keeps an edge even among the patient, since it can serve more cars in a day.

For planners the message is a practical one. Before arguing about plugs and robots, find out how much local drivers mind waiting. A city of commuters who park all day may do well with chargers. One full of taxi-drivers, for whom time is money, may not.

</div>
<div class="research-aside">
<p class="research-note">Yang, Z., Wang, S., &amp; Zhang, Y. J. (2026). Working paper.</p>
<p><a href="{{ '/research/' | relative_url }}">All research</a></p>
</div>
</div>
