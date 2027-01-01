<img src="assets/tiles.svg" width="100%" alt="A wall of blue and turquoise star tiles. One star is wrong.">

# I read other people's code until something confesses.

I'm Umar, a security researcher in Tashkent. I install open-source apps in my own lab, break them, and tell the maintainers in private. When nothing breaks, I build my own.

One star in that wall is wrong. If you scrolled past it, please stop approving your own pull requests.

<details>
<summary>I give up, show me</summary>
<br>

Third row, ninth star. Its flower has seven petals. The other 47 have eight.

</details>

## Receipts

| What I found | Proof |
|:--|:--|
| **Pangolin.** One regex from one team's admin could freeze the server for every other team | [CVE-2026-151147](https://www.cve.org/CVERecord?id=CVE-2026-151147) · [advisory](https://github.com/fosrl/pangolin/security/advisories/GHSA-q435-g5g9-3j59) |
| **Mission Control.** One AI agent's key could rewrite any other agent. The fix for an older CVE had missed it \* | [CVE-2026-156022](https://www.cve.org/CVERecord?id=CVE-2026-156022) · [advisory](https://github.com/builderz-labs/mission-control/security/advisories/GHSA-5xmx-rh59-cjq7) |
| **Mailu.** Imported mail could come out signed as somebody else's domain | [advisory](https://github.com/Mailu/Mailu/security/advisories/GHSA-mwf9-v4mm-4cqw) |
| **Mailu.** A mailbox user could send mail signed as another domain on the same server \* | [advisory](https://github.com/Mailu/Mailu/security/advisories/GHSA-g2jm-w9h3-6pq2) |
| **Mailu.** Anyone could look up where private addresses forward to, without logging in \* | [advisory](https://github.com/Mailu/Mailu/security/advisories/GHSA-jqc7-h5gc-p468) |

Everything here is fixed. The ones that aren't fixed yet are not on this list.

<sub>\* Someone else reported it too, so we share the credit. AI does a lot of the reading and testing for me. Nothing gets sent until there's proof. The stories are in [advisories](https://github.com/yuldashevumar99-dot/advisories).</sub>

## Things I built

<table>
<tr>
<td colspan="2" valign="top">
<a href="https://yuldashevumar99-dot.github.io/your-regex-is-next/"><img src="assets/regex.png" width="100%" alt="Your regex is next: a wall of blue star tiles, stuck in the middle of a turn because of one orange star"></a>
<h3><a href="https://github.com/yuldashevumar99-dot/your-regex-is-next">Your regex is next</a></h3>
<p>Paste a regex. If a stranger can freeze your server with it, you get the text that does it. Every star on that wall is a visitor, and you can make them all wait. <a href="https://yuldashevumar99-dot.github.io/your-regex-is-next/">Try it</a>.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://yuldashevumar99-dot.github.io/along/"><img src="assets/along.jpg" width="100%" alt="Along: a study timer over a window with a cat looking at the sea at dusk"></a>
<h3><a href="https://github.com/yuldashevumar99-dot/along">Along</a></h3>
<p>A study timer with a cat who watches you work. Five windows to sit at. The music isn't recorded, a Python script makes it. <a href="https://yuldashevumar99-dot.github.io/along/">Open it</a>.</p>
</td>
<td width="50%" valign="top">
<a href="https://apps.microsoft.com/detail/9NG2LJ5P0CH4"><img src="assets/readcat.jpg" width="100%" alt="ReadCat: a tired cat in glasses reading a PDF at 3 AM"></a>
<h3><a href="https://apps.microsoft.com/detail/9NG2LJ5P0CH4">ReadCat</a></h3>
<p>A PDF and EPUB reader for Windows. No account, no ads, no tracking. It remembers the page you fell asleep on. On the Microsoft Store.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yuldashevumar99-dot/imlo-bot"><img src="assets/imlo.jpg" width="100%" alt="The word Imlo written with a fountain pen"></a>
<h3><a href="https://github.com/yuldashevumar99-dot/imlo-bot">Imlo</a></h3>
<p>A Telegram bot that fixes your Uzbek. It already writes the new Uzbek alphabet, months before it starts in April 2027.</p>
</td>
<td width="50%" valign="top">
<a href="https://apps.microsoft.com/detail/9NV8NWB1CLTB"><img src="assets/screen-scanner.jpg" width="100%" alt="Screen Scanner: a meeting note on the left, its text on the right"></a>
<h3><a href="https://github.com/yuldashevumar99-dot/screen-scanner">Screen Scanner</a></h3>
<p>Alt+C, drag, and any text on your screen is on your clipboard. Even the error message that won't let you select it. Works offline. On the Microsoft Store.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/furrow.jpg" width="100%" alt="The website of Furrow, a made-up farm startup, with a map of field stress">
<h3>Furrow</h3>
<p>A hacking machine built around a real CVE. It looks like a farm startup. It's full of traps for people who let an AI play for them. The first group that tried it didn't finish. Private.</p>
</td>
<td width="50%" valign="top">
<a href="https://yuldashevumar99-dot.github.io/counterforce-game/"><img src="assets/counterforce.jpg" width="100%" alt="Counterforce: a row of missiles crossing a dark map of Europe towards a red circle of defences"></a>
<h3><a href="https://github.com/yuldashevumar99-dot/counterforce-game">Counterforce</a></h3>
<p>A strategy game where you don't lose because you're weak. You lose because you run out of interceptors. <a href="https://yuldashevumar99-dot.github.io/counterforce-game/">Play it</a> in your browser.</p>
</td>
</tr>
</table>

## Opinions nobody asked for

- "We're self-hosted, nobody will attack us" is how most of my reports start.
- Rust won't save you from a missing permission check. You'll just skip it faster.
- If your README says "military-grade encryption", I already know where to look.
- Your login page has 2FA. Your API never asks who's calling. Guess which one I try first.
- A green CI badge means your tests agree with your bugs.
- Yes, I use AI to find bugs. So does whoever is attacking you. Mine writes to you first.
- My first CVE was a slow regex. Go ahead, laugh. Then check yours.

## House rules

1. My own lab, or your written permission. Nothing in between.
2. The maintainer hears it first. You hear it after the fix.
3. No proof, no report.

[Website](https://yuldashevumar99-dot.github.io) · [LinkedIn](https://www.linkedin.com/in/umaryuldashev) · [Email](mailto:yuldashevumar99@gmail.com)
