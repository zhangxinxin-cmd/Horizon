---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 24 items, 6 important content pieces were selected

---

1. [Gemini Leak Exposed Every User's Chat Titles via Task-Update Feed](#item-1) ⭐️ 8.0/10
2. [TypeScript 7.1's Content Mapper API Is a Big Deal](#item-2) ⭐️ 8.0/10
3. [Tool for blocking Anthropic's crawler sparks Hacker News debate on AI scraping](#item-3) ⭐️ 8.0/10
4. [Cloudflare Reportedly Blocks Firefox Private Mode With uBlock as Bots](#item-4) ⭐️ 8.0/10
5. [China's MSS says Optimizely flaw used to inject malware into 178 organizations' websites](#item-5) ⭐️ 8.0/10
6. [Emby subtitle conversion endpoint flaw enables unauthenticated RCE](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Gemini Leak Exposed Every User's Chat Titles via Task-Update Feed](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

Security researcher Paul Koeck disclosed that Gemini's "Punctual" task-update feed broadcast chat titles and chat IDs across accounts, and that the stream could be read even by signed-out clients with no user ID, chat link, or Google account. Google fixed the issue on November 19 after a roughly 70-day remediation window and awarded a $31,337 bug bounty. The bug is a straightforward cross-tenant data leak in a flagship AI product: conversation titles routinely encode sensitive personal or business context, so the exposure was a privacy problem even without message bodies. It also raises questions about whether the feed only affected consumer @gmail.com accounts or extended to Workspace and corporate Cloud orgs, which administrators are now pressing Google to clarify. Koeck reported that whenever Gemini emitted a title update for a chat over the feed, it surfaced in his browser without any authentication or targeting information, meaning the titles were effectively broadcast to whoever was listening. The case is notable for the unusually long 70-day fix window and for a bounty of $31,337, one of Google's higher awards but still modest relative to the potential reputational damage.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**Background**: Gemini is Google's AI assistant, available both to consumers and inside Google Workspace apps, and it automatically generates short titles for conversations so users can find them later. "Punctual," referenced in the writeup, is the task-update feed that pushes chat updates to clients; a feed that leaks across accounts turns a routine convenience feature into a cross-user information disclosure. Security researchers typically follow coordinated vulnerability disclosure, where a vendor gets a set period — historically 90 days — to patch before details are published, a norm that has recently been shortened by Google Project Zero and Anthropic.

<details><summary>References</summary>
<ul>
<li><a href="https://paul.koeck.dev/writeups/gemini-chat-titles">How I Got a Live Feed of Everyone’s Gemini Chat Titles</a></li>
<li><a href="https://news.lavx.hu/article/gemini-chat-titles-leaked-across-accounts-through-punctual-task-updates">Gemini chat titles leaked across accounts through Punctual ...</a></li>
<li><a href="https://dev.to/damiano_builds/ninety-days-became-thirty-what-the-disclosure-deadline-collapse-actually-teaches-3g3d">Ninety Days Became Thirty: What the Disclosure ... - DEV Community</a></li>

</ul>
</details>

**Discussion**: Commenters were baffled that such a basic flaw reached production at a company with Google's reputation, with several arguing that internal review processes and AI tooling should have flagged a leak of private data to a broader scope. Others focused on the 70-day remediation window, calling it "INSANE," and on the $31,337 bounty, which some felt was too low for an issue with real PR-nightmare potential. A Workspace admin said they would be asking their Google account reps whether the stream also exposed corporate accounts and their own Cloud orgs.

**Tags**: `#security`, `#google`, `#gemini`, `#vulnerability-disclosure`, `#privacy`

---

<a id="item-2"></a>
## [TypeScript 7.1's Content Mapper API Is a Big Deal](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 8.0/10

Colin McDonnell — creator of Zod — published an essay arguing that TypeScript 7.1's new Content Mapper API is the biggest TypeScript feature in years: a first-party plugin system built directly into tsc that lets TypeScript type-check non-TypeScript files such as .sql, .graphql, .vue, and CSS Modules. Instead of pasting SQL into template strings and losing all type information, developers can now get inline, type-safe diagnostics for embedded languages. This closes a long-standing gap where SQL, GraphQL, and template code were opaque strings to the compiler, and it could reshape the ORM and query-builder ecosystem by making much of that machinery unnecessary or far thinner. It also strengthens TypeScript's position as a lingua franca that can bridge typed checks into non-TS domains — a property commenters see as increasingly valuable in an AI-assisted coding workflow where strict types provide a ready-made verification loop. Per the documentation, a content mapper communicates with TypeScript over JSON-RPC on STDIO, and content-mapped source files can be inspected through the compiler's JavaScript API. The feature currently requires a TypeScript 7.1 nightly build and the --runExternalCode flag, and the upstream API is new and explicitly may still change.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**Background**: TypeScript normally only understands .ts/.js-family files, so SQL queries and similar embedded languages inside template literals are just strings to the compiler — no column names, no result types, no error checking. Content mappers extend tsc itself so that when it encounters a file of another language, it delegates to a plugin that translates that content into a typed view of TypeScript types. Previously this kind of tooling had to be bolted on through language-server hacks or IDE-only plugins, whereas this is a supported, first-party extension point in the compiler.

<details><summary>References</summary>
<ul>
<li><a href="https://www.typescriptlang.org/docs/handbook/advanced-types.html">TypeScript : Documentation - Advanced Types</a></li>
<li><a href="https://medium.com/@vbilopav/end-to-end-static-type-checking-postgresql-to-typescript-74664ea5159c">End-to-End Static Type Checking : PostgreSQL to TypeScript | Medium</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic: one pointed to Java's Manifold as a comparable tool offering type-safe inline SQL, GraphQL, JSON, and XML out of the box, while others predicted that SQL mapping will make many ORMs unnecessary and greatly simplify the ones that remain. A notable pushback came from a commenter citing Rich Hickey's argument that globally shared types are an anti-pattern, since each context should define only the types it needs — and several readers said their first reaction was less excitement than wondering how AI agents would use the feature, reflecting a shift in how they relate to their tooling.

**Tags**: `#typescript`, `#programming-languages`, `#type-systems`, `#orm`, `#api-design`

---

<a id="item-3"></a>
## [Tool for blocking Anthropic's crawler sparks Hacker News debate on AI scraping](https://github.com/LEXUGE/robotic) ⭐️ 8.0/10

A GitHub repository (LEXUGE/robotic) offering a way to block Anthropic's crawler traffic from websites reached the front page of Hacker News, drawing roughly 1,379 points and about 600 comments. Commenters noted that the repository was apparently taken down shortly after hitting the front page. It crystallizes a growing fight over publisher consent: site owners increasingly want to opt out of AI training crawls, while businesses argue they cannot afford to be invisible to AI assistants that now drive discovery. As Anthropic splits its crawling into distinct user agents for training, search, and user-initiated fetches, practical blocking tools and clear policy choices matter to anyone running a content site. Anthropic runs four separate user agents — ClaudeBot for training, Claude-SearchBot for search indexing, Claude-User for user-initiated fetches, and claude-code for its CLI — each controllable independently in robots.txt, though robots.txt is only advisory and ignores are common. Practitioners in the thread suggested layering defenses such as .htaccess/user-agent rules, fail2ban rules triggered by repeated 404s, and human-invisible honeypot links to catch bots that disregard the file.

hackernews · ashbreaker · Dec 20, 12:37 · [Discussion](https://news.ycombinator.com/item?id=50976255)

**Background**: AI crawlers automatically fetch pages across the web so that companies can train large language models or answer user queries with fresh information; robots.txt is the decades-old plain-text convention that tells crawlers which paths they may visit, but compliance is voluntary. Cloudflare and other vendors now offer managed robots.txt files and one-click AI bot blocking, and many publishers choose a split policy — blocking training bots such as GPTBot or ClaudeBot while still allowing Googlebot so they keep their search rankings.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler">Does Anthropic crawl data from the web, and how can site ...</a></li>
<li><a href="https://www.xseek.io/docs/claude-user-agents">Claude user agents — xSeek Docs</a></li>
<li><a href="https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/">robots.txt setting · Cloudflare bot solutions docs</a></li>

</ul>
</details>

**Discussion**: Sentiment was broadly sympathetic to publishers but split on strategy: one commenter pitched his own GPL-licensed tool AI-drop for blocking misbehaving crawlers, another described honeypot broken links plus fail2ban rules that permanently ban repeat offenders, and a business owner countered that companies cannot afford to be ignored by AI. Others questioned why the repository disappeared after reaching the front page, while one writer said he is considering publishing only half a post with the key point behind an "I'm human" button because AI firms keep profiting from his work.

**Tags**: `#ai-scraping`, `#web-crawlers`, `#content-ownership`, `#robots-txt`, `#hacker-news-discussion`

---

<a id="item-4"></a>
## [Cloudflare Reportedly Blocks Firefox Private Mode With uBlock as Bots](https://lemmy.ml/pictrs/image/62b066e7-d3b4-43c0-b8a2-b4b4f6d5fe2f.jpeg) ⭐️ 8.0/10

A Hacker News thread (668 points, 333 comments) surfaced reports that Cloudflare's bot detection is blocking users running plain Firefox with private browsing enabled and uBlock Origin installed, while the identical setup on Chromium-based browsers gets through. Users describe being locked out of large parts of the web without having made any unusual configuration tweaks. Cloudflare fronts a very large share of websites, so its bot-detection decisions effectively act as gatekeeping for the web and can penalize privacy-conscious users, pushing them back toward Chrome and Google's ecosystem. The episode highlights how anti-bot and anti-fingerprinting goals can directly conflict, with legitimate hardened browsers misclassified as automation. Cloudflare's bot solutions combine multiple detection engines, including JA3/JA4 TLS fingerprints, JavaScript challenges, browser fingerprinting and behavioral analysis, so a client that deviates from mainstream defaults can look automated even without botting. Commenters note that Tor Browser generally passes challenges while customized Firefox configurations fail, and that the original submission was only a low-quality image link.

hackernews · ferfumarma · Dec 20, 11:13 · [Discussion](https://news.ycombinator.com/item?id=50975635)

**Background**: Browser fingerprinting identifies users not through cookies but through dozens of signals a browser exposes by default — user-agent string, screen and font metrics, TLS handshake characteristics and more — producing a profile that can persist across sites even in private mode or behind a VPN. Firefox ships protections against this, including Enhanced Tracking Protection (strict mode also blocks suspected fingerprinters in private browsing) and an optional resistFingerprinting setting, while uBlock Origin blocks ads, trackers and third-party scripts. Because Cloudflare sits in front of a huge number of sites, its bot defenses inspect these same signals, and hardening a browser — or changing only some of them — can make it stand out as unusual rather than anonymous.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.cloudflare.com/bots/concepts/bot-detection-engines/">Bot detection engines · Cloudflare bot solutions docs</a></li>
<li><a href="https://developers.cloudflare.com/bots/additional-configurations/ja3-ja4-fingerprint/">JA3/JA4 fingerprint · Cloudflare bot solutions docs</a></li>
<li><a href="https://support.mozilla.org/en-US/kb/firefox-protection-against-fingerprinting">Firefox's protection against fingerprinting | Firefox Help Step-by-step guide to harden Firefox for anti-fingerprinting ... Does uBO protect against fingerprinting? · gorhill/uBlock ... Browser Fingerprinting Protection | Firefox — Firefox.com Fingerprinting Isn’t Stopped by Private Browsing</a></li>

</ul>
</details>

**Discussion**: Sentiment is broadly critical: one commenter reports being completely blocked with stock Firefox plus private browsing and uBlock while Chromium passes, calling it wild to be locked out of much of the net for not using a Google product and hoping it is only a bug. Others report Kagi search hitting Cloudflare challenges on every query (forcing a family to cancel) and float ideas for alternative internet protocols, while a dissenting commenter argues Tor Browser has worked fine for years and that non-default configs look like bots rather than protecting users — only browser makers, not users, can meaningfully defeat fingerprinting.

**Tags**: `#privacy`, `#cloudflare`, `#browser-fingerprinting`, `#web-standards`, `#bot-detection`

---

<a id="item-5"></a>
## [China's MSS says Optimizely flaw used to inject malware into 178 organizations' websites](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 8.0/10

China's Ministry of State Security disclosed that attackers exploited a vulnerability in website-optimization platform Optimizely to inject malicious scripts into the official websites of 178 organizations, including BBC, CNN, HSBC, Zoom and IKEA. The victim organizations' servers were never breached — the malicious script was served through Optimizely's own CDN alongside legitimate resources, and the payload was rewritten 26 times in a single day. This is the same class of client-side supply-chain compromise seen in the Magecart and polyfill.io incidents: a single trusted third-party script vendor can expose hundreds of high-traffic sites simultaneously, without any of them being individually hacked. It underscores that organizations must inventory and monitor every third-party script they load, not just their own servers. Security researcher Scott Helme of Report URI said researchers examined 1,611 Optimizely site scripts and found 188 infected with malicious code, spanning 178 organizations; the injected payload was built to steal cryptocurrency, payment-card data and browser information. On-chain records show the attackers' wallet received multiple cryptocurrency payments, though how many card numbers and login credentials actually reached the attackers' servers remains unknown.

telegram · zaihuapd · Dec 20, 03:02

**Background**: Optimizely is a widely used web experimentation and A/B-testing platform; sites embed its snippet, which pulls JavaScript from Optimizely's CDN to dynamically rewrite page content, so that script runs with the same privileges as the host page and can read anything entered into forms. Because the code arrives from a domain the site operator trusts, CDN-level tampering looks like a normal resource to both the site and the browser. This mirrors the Magecart payment-skimming campaign and the polyfill.io incident, where a third-party script host was abused to distribute malicious JavaScript to tens of thousands of sites.

<details><summary>References</summary>
<ul>
<li><a href="https://www.163.com/dy/article/LBUPT16Q0511B8LM.html">Optimizely 安全 漏 洞 遭利用：汇丰、宜家、Zoom等 178 家知名网站被投毒</a></li>
<li><a href="https://www.ithome.com/1/028/259.htm">Optimizely 安全 漏 洞 遭利用：汇丰、宜家、Zoom 等 178 ...</a></li>
<li><a href="https://juejin.cn/post/7385061036828917760">震惊：polyfill.io被 攻 击 ，影响10万+网站Sansec...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain-attack`, `#CDN`, `#web-security`, `#third-party-scripts`

---

<a id="item-6"></a>
## [Emby subtitle conversion endpoint flaw enables unauthenticated RCE](http://4.10.2.0/) ⭐️ 8.0/10

A GitHub security advisory disclosed that Emby Server's unauthenticated subtitle conversion endpoint is vulnerable to argument injection, letting crafted requests pass attacker-controlled parameters to ffmpeg. The advisory states that a deterministic, credential-free exploit chain was verified on Emby Server 4.10.2.0, chaining the injection to a heap out-of-bounds write in the bundled AC-4 decoder to achieve arbitrary file write and, ultimately, code execution. Emby Server is a widely self-hosted media server, and the advisory says any deployment with an internet- or network-reachable HTTP port is in scope, meaning exposure is not limited to unusual configurations. The chain escalates from an unauthenticated request to administrator takeover and code execution as the service account, which makes patching or restricting access to the HTTP port operationally urgent for home-lab and small-business operators alike. Per the advisory, the exploit can create or truncate files in any path writable by the service user, then reset the configuration to re-enter the setup wizard and obtain administrator rights before running code as that service user. The report was submitted with AI assistance, and no community discussion or confirmed fixed version was included in the item itself, so affected operators should verify patch status directly with the vendor.

telegram · zaihuapd · Dec 20, 11:18

**Background**: Emby Server is a self-hosted media server that organizes and streams video, audio, and photos to client apps across devices. Its subtitle conversion feature relies on ffmpeg to extract or transcode embedded subtitle streams, and argument injection happens when user-influenced values reach the ffmpeg command line without proper sanitization, letting an attacker smuggle extra ffmpeg options. AC-4 is Dolby's next-generation broadcast audio codec; a decoder implementation that mishandles malformed input can produce a heap out-of-bounds write, which attackers can turn into arbitrary file writes or control-flow hijacking.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/EmbySupport/Emby.Security/security/advisories/GHSA-vfxf-qh5w-fjfw">Unauthenticated argument injection in subtitle conversion → ...</a></li>
<li><a href="https://github.com/ferrellsl/ffmpeg-ac4">FFmpeg with an AC-4 audio decoder - GitHub</a></li>
<li><a href="https://www.videohelp.com/software/Emby">Emby Server 4.10.3.0 / 4.11.0.26 Beta Download Free - VideoHelp</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#RCE`, `#Emby`, `#ffmpeg`

---