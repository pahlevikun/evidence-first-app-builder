# &lt;Product&gt;: visual QA runbook

Release candidate: &lt;commit/build&gt;. Date: &lt;YYYY-MM-DD&gt;. Operator: &lt;name&gt;.
This file is the human-closure instrument: an agent may prepare every artifact,
but the sign-off at the bottom is written by a person, with a name and a date.

## Quick path (15 minutes)

1. &lt;command to launch the app on the target&gt;
2. Walk the golden flow: &lt;journey keys in order, one line each&gt;
3. Flip each switch in the matrix below and re-walk the main journey.

## QA matrix

| Mode | How to enable | What to look at | Result |
|---|---|---|---|
| Light theme | &lt;step&gt; | contrast, dividers, shadows | &lt;pass/fail + note&gt; |
| Dark theme | &lt;step&gt; | no pure black inversion artifacts, image treatment | &lt;pass/fail&gt; |
| RTL (if shipped) | &lt;step&gt; | mirrored layout, unmirrored media, arrows | &lt;pass/fail&gt; |
| Reduced motion | &lt;step&gt; | nothing animates that should not, nothing breaks | &lt;pass/fail&gt; |
| Smallest supported device | &lt;step&gt; | clipping, overlap, touch targets | &lt;pass/fail&gt; |
| Offline | &lt;step&gt; | every offline-capable feature still works, errors honest | &lt;pass/fail&gt; |

## Per-screen evidence

| Journey | Screen | Light | Dark | Issue found | Severity |
|---|---|---|---|---|---|
| &lt;J-key&gt; | &lt;S-id&gt; | &lt;screenshot path&gt; | &lt;screenshot path&gt; | &lt;none / description&gt; | &lt;blocking/cosmetic&gt; |

## Sign-off

<Name, date, verdict: ship / ship with known cosmetic issues listed / do not ship.
Known issues accepted here are copied into the release checklist as nonblocking
limits — never left as memory.>
