---
layout: page
title: "The Secret Treasure – Pirate Excursion in Samaná"
permalink: /secret-treasure/
---
{% if site.data.tour_availability.treasure_hunt == true %}
<p>Find the latest itinerary and booking details on our official Pirate Treasure Hunt page.</p>
<a class="btn" href="{{ '/treasure-hunt/' | relative_url }}">Explore the Pirate Treasure Hunt</a>
{% else %}
{% include tour-paused.html %}
{% endif %}
