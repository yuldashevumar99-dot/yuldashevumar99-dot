<img src="assets/tiles.svg" width="100%" alt="A wall of blue and turquoise star tiles. One star is wrong.">

# I read other people's code until something confesses.

I'm Umar, a security researcher in Tashkent. I install open-source apps in my own lab, break them, and tell the maintainers in private.

**2 CVEs. 5 published advisories. 17 more accepted, waiting to be published.**

One star in that wall is wrong. If you scrolled past it, please stop approving your own pull requests.

<details>
<summary>I give up, show me</summary>
<br>

Third row, ninth star. Its flower has seven petals. The other 47 have eight.

</details>

## Receipts

<table>
<tr>
<th align="left">What I found</th>
<th align="left">Proof</th>
</tr>
<tr>
<td><b>Pangolin</b> (24k stars). One regex from one team's admin could freeze the server for every other team<br><sub>Slow regex, CWE-1333, medium</sub></td>
<td nowrap><a href="https://www.cve.org/CVERecord?id=CVE-2026-151147">CVE-2026-151147</a><br><a href="https://github.com/fosrl/pangolin/security/advisories/GHSA-q435-g5g9-3j59">advisory</a></td>
</tr>
<tr>
<td><b>Mission Control</b>* (6k stars). One AI agent's key could rewrite any other agent. The fix for an older CVE had missed it<br><sub>Missing permission check, CWE-862, high</sub></td>
<td nowrap><a href="https://www.cve.org/CVERecord?id=CVE-2026-156022">CVE-2026-156022</a><br><a href="https://github.com/builderz-labs/mission-control/security/advisories/GHSA-5xmx-rh59-cjq7">advisory</a></td>
</tr>
<tr>
<td><b>Mailu</b> (7k stars). Imported mail could come out signed as somebody else's domain<br><sub>Spoofing, CWE-290, medium</sub></td>
<td nowrap><a href="https://github.com/Mailu/Mailu/security/advisories/GHSA-mwf9-v4mm-4cqw">advisory</a></td>
</tr>
<tr>
<td><b>Mailu</b>*. A mailbox user could send mail signed as another domain on the same server<br><sub>Path traversal, CWE-22, medium</sub></td>
<td nowrap><a href="https://github.com/Mailu/Mailu/security/advisories/GHSA-g2jm-w9h3-6pq2">advisory</a></td>
</tr>
<tr>
<td><b>Mailu</b>*. Anyone could look up where private addresses forward to, without logging in<br><sub>Data leak, CWE-200, medium</sub></td>
<td nowrap><a href="https://github.com/Mailu/Mailu/security/advisories/GHSA-jqc7-h5gc-p468">advisory</a></td>
</tr>
</table>

Everything here is fixed. The ones that aren't fixed yet are not on this list.

<sub>\* Someone else reported it too, so we share the credit. AI does a lot of the reading and testing for me. Nothing gets sent until there's proof. The stories are in [advisories](https://github.com/UMAR-YULDOSHEV/advisories).</sub>

## How I hunt

1. **I read the last fix first.** Somebody locked the door that got reported. I try the window next to it. Mission Control fell that way.
2. **I ask every route who's calling.** If nobody answers, that's a report.
3. **I don't stop at one project.** The same mistake lives in other repos too, so CodeQL or my own scanner checks hundreds of them for it.

On the bench: CodeQL, Burp, ZAP, ffuf, Nmap, Kali and Docker.

## Things I built to break things

<table>
<tr>
<td colspan="2" valign="top">
<a href="https://umar-yuldoshev.github.io/your-regex-is-next/"><img src="assets/regex.png" width="100%" alt="Your regex is next: a wall of blue star tiles, stuck in the middle of a turn because of one orange star"></a>
<h3><a href="https://github.com/UMAR-YULDOSHEV/your-regex-is-next">Your regex is next</a></h3>
<p>Paste a regex. If a stranger can freeze your server with it, you get the text that does it. Of 3,000 regexes from the most used npm packages, it froze 523. Every star on that wall is a visitor, and you can make them all wait. <a href="https://umar-yuldoshev.github.io/your-regex-is-next/">Try it</a>.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/UMAR-YULDOSHEV/furrow"><img src="assets/furrow.jpg" width="100%" alt="A drone over green and golden fields, with mountains behind. The cover of Furrow, a made-up farm startup"></a>
<h3><a href="https://github.com/UMAR-YULDOSHEV/furrow">Furrow</a></h3>
<p>A hacking machine built around a real CVE. It looks like a farm startup. It's full of traps for people who let an AI play for them. The first group that tried it didn't finish.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/UMAR-YULDOSHEV/meridian"><img src="assets/meridian.jpg" width="100%" alt="A dark office building at night, mirrored in the wet ground. One window is lit"></a>
<h3><a href="https://github.com/UMAR-YULDOSHEV/meridian">Meridian</a></h3>
<p>A company helpdesk with one way in, all the way to root. GitHub builds it and hacks it after every change, so I know it's still broken. It starts with one command.</p>
</td>
</tr>
</table>

## When nothing breaks, I build

<table>
<tr>
<td width="33%" valign="top">
<a href="https://umar-yuldoshev.github.io/along/"><img src="assets/along.jpg" width="100%" alt="Along: a study timer over a window with a cat looking at the sea at dusk"></a>
<p><b><a href="https://github.com/UMAR-YULDOSHEV/along">Along</a></b><br>A study timer with a cat who watches you work. <a href="https://umar-yuldoshev.github.io/along/">Open it</a>.</p>
</td>
<td width="33%" valign="top">
<a href="https://github.com/UMAR-YULDOSHEV/imlo-bot"><img src="assets/imlo.jpg" width="100%" alt="The word Imlo written with a fountain pen"></a>
<p><b><a href="https://github.com/UMAR-YULDOSHEV/imlo-bot">Imlo</a></b><br>A Telegram bot that fixes your Uzbek, in the new alphabet too.</p>
</td>
<td width="33%" valign="top">
<a href="https://umar-yuldoshev.github.io/counterforce-game/"><img src="assets/counterforce.jpg" width="100%" alt="Counterforce: a row of missiles crossing a dark map of Europe towards a red circle of defences"></a>
<p><b><a href="https://github.com/UMAR-YULDOSHEV/counterforce-game">Counterforce</a></b><br>A strategy game you lose by running out of interceptors. <a href="https://umar-yuldoshev.github.io/counterforce-game/">Play it</a>.</p>
</td>
</tr>
</table>

Older experiments, still on the Microsoft Store: [ReadCat](https://apps.microsoft.com/detail/9NG2LJ5P0CH4), a PDF and EPUB reader, and [Screen Scanner](https://apps.microsoft.com/detail/9NV8NWB1CLTB), which copies text from anything on your screen.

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

[Website](https://umar-yuldoshev.github.io) · [LinkedIn](https://www.linkedin.com/in/umaryuldashev) · [Email](mailto:yuldashevumar99@gmail.com)
