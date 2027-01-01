---
title: The lab
permalink: /lab/
---
## Hardware

<div class="scroll"><table><thead><tr><th>Node</th><th>Machine</th><th>Memory</th><th>Disk</th><th>Planned job</th></tr></thead><tbody>
{% for n in site.data.nodes %}<tr><td>{{ n.name }}</td><td>{{ n.machine }}</td><td>{{ n.memory }}</td><td>{{ n.disk }}</td><td>{{ n.job }}</td></tr>
{% endfor %}</tbody></table></div>

The nodes connect through a TP-Link TL-SG108E, an 8-port managed switch.

## Network

<div class="scroll"><svg viewBox="0 0 860 270" role="img" aria-label="The home router connects to the switch, and the switch connects to node1 through node5">
<g fill="none" stroke="currentColor" stroke-width="1.5"><path d="M430 52V92M430 138V165M90 200V165H770V200M260 165V200M430 165V200M600 165V200"/>
<rect x="330" y="8" width="200" height="44" rx="4"/><rect x="330" y="92" width="200" height="46" rx="4"/>
{% for n in site.data.nodes %}{% assign x = forloop.index0 | times: 170 | plus: 15 %}<rect x="{{ x }}" y="200" width="150" height="56" rx="4"/>{% endfor %}</g>
<g fill="currentColor" text-anchor="middle" font-size="15"><text x="430" y="35">Home router</text><text x="430" y="120">TL-SG108E switch</text>
{% for n in site.data.nodes %}{% assign x = forloop.index0 | times: 170 | plus: 90 %}<text x="{{ x }}" y="224" font-weight="600">{{ n.name }}</text><text x="{{ x }}" y="244" font-size="13">{{ n.address }}</text>{% endfor %}</g>
</svg></div>

These are private addresses, so they only work inside the house. The servers use fixed addresses from .11 to .14, kept outside the range the router hands out automatically. node5 is left out for now.

## Why these choices

- **Fixed addresses:** the other nodes need to find a server in the same place every time.
- **Wired Ethernet:** it is steadier than Wi-Fi for computers that depend on each other.
- **Ubuntu Server:** it has no desktop, which leaves more memory for the actual work.
- **Reused laptops:** they add practice machines without buying more hardware.
