<h1 data-section-id="190wwno" data-start="160" data-end="178" class="PDq2pG_selectionAnchorContainer">Wallet Structure<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<h2 data-section-id="rzkdgm" data-start="180" data-end="191">Overview</h2>
<p data-start="193" data-end="280">PICoin uses multiple Stellar wallets instead of keeping all tokens in a single account.</p>
<p data-start="282" data-end="411">Each wallet has a specific purpose. This makes the project easier to manage, improves transparency, and reduces operational risk.</p>
<p data-start="413" data-end="489">No wallet should ever be used for purposes other than those described below.</p>
<hr data-start="491" data-end="494">
<h2 data-section-id="1iokpkh" data-start="496" data-end="506">Wallets</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Wallet | Purpose
-- | --
Issuer | Creates the PIC asset. Does not participate in daily operations.
ICO | Holds the initial allocation for the public token sale.
Treasury | Main treasury wallet used for long-term distribution of PIC.
MyTeam | Team allocation for development and long-term incentives.
Volunteers | Rewards for volunteers and community contributors.
Org | Operational expenses, partnerships, legal and administrative activities.
Reserve | Strategic reserve for future needs and emergency situations.

</div></div>
<hr data-start="1097" data-end="1100">
<h2 data-section-id="1dxqsnq" data-start="1102" data-end="1124">Security Principles</h2>
<p data-start="1126" data-end="1180">The wallet structure follows several basic principles:</p>
<ul data-start="1182" data-end="1289">
<li data-section-id="kti7zs" data-start="1182" data-end="1215">
separation of responsibilities;
</li>
<li data-section-id="3oy2ez" data-start="1216" data-end="1231">
transparency;
</li>
<li data-section-id="rcl8yc" data-start="1232" data-end="1261">
minimized operational risk;
</li>
<li data-section-id="1pqw72i" data-start="1262" data-end="1289">
long-term sustainability.
</li>
</ul>
<p data-start="1291" data-end="1372">Whenever possible, long-term wallets should remain offline or under cold storage.</p>
<hr data-start="1374" data-end="1377">
<h2 data-section-id="bteudp" data-start="1379" data-end="1399">Distribution Flow</h2>
<p data-start="1401" data-end="1434">The Issuer creates the PIC asset.</p>
<p data-start="1436" data-end="1509">After issuance, tokens are distributed according to the Tokenomics model:</p>
<pre class="overflow-visible! px-0!" data-start="1511" data-end="1615"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Issuer</span><br><span>   │</span><br><span>   ├── ICO</span><br><span>   ├── Treasury</span><br><span>   ├── MyTeam</span><br><span>   ├── Volunteers</span><br><span>   ├── Org</span><br><span>   └── Reserve</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="1617" data-end="1687">No additional PIC tokens can be created beyond the fixed total supply.</p>
<hr data-start="1689" data-end="1692">
<h2 data-section-id="vzi1d9" data-start="1694" data-end="1709">Transparency</h2>
<p data-start="1711" data-end="1790">The balances of Stellar wallets are publicly visible on the Stellar blockchain.</p>
<p data-start="1792" data-end="1876">This allows anyone to independently verify token distribution and treasury balances.</p>
<p data-start="1878" data-end="1943">Transparency is one of the core principles of the PICoin project.</p>
<hr data-start="1945" data-end="1948">
<h2 data-section-id="mr4p7f" data-start="1950" data-end="1972">Future Improvements</h2>
<p data-start="1974" data-end="2074">As the project evolves, wallet management may incorporate additional security mechanisms, including:</p>
<ul data-start="2076" data-end="2187">
<li data-section-id="68ptd4" data-start="2076" data-end="2108">
multi-signature authorization;
</li>
<li data-section-id="1kj5dih" data-start="2109" data-end="2138">
hardware wallet protection;
</li>
<li data-section-id="i37ds4" data-start="2139" data-end="2187">
governance procedures for treasury operations.
</li>
</ul>
<p data-start="2189" data-end="2284">These improvements are intended to strengthen security without changing the fixed token supply.</p>
<hr data-start="2286" data-end="2289">
<p data-start="2291" data-end="2303"><strong data-start="2291" data-end="2303">See also</strong></p>
<ul data-start="2305" data-end="2391">
<li data-section-id="1j3rmef" data-start="2305" data-end="2311">
Home
</li>
<li data-section-id="3vqkmv" data-start="2312" data-end="2326">
About PICoin
</li>
<li data-section-id="1dv6eqi" data-start="2327" data-end="2338">
Core Idea
</li>
<li data-section-id="9euumk" data-start="2339" data-end="2347">
Vision
</li>
<li data-section-id="6u04yf" data-start="2348" data-end="2362">
How It Works
</li>
<li data-section-id="d5rctk" data-start="2363" data-end="2375">
Tokenomics
</li>
<li data-section-id="baonxo" data-start="2376" data-end="2385">
Roadmap
</li>
<li data-section-id="1o4jha" data-start="2386" data-end="2391">
FAQ</li></ul>