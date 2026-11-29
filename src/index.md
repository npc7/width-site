---
layout: layouts/page.njk
bodyClass: home-v2
title: For stablecoin risk, Asia looks to Width
fullTitle: Width | For stablecoin risk, Asia looks to Width
description: Width is a blockchain data and risk intelligence company based in Asia and focused on stablecoins. We build the onchain risk database for USDT and USDC, with 200 million labeled addresses, our own sanctions data and fund paths you can check. Exchanges, wallets, payment firms, custodians and investigators use DART to decide what is safe to accept.
sections:
  - type: ledger
    eyebrow: WIDTH · Blockchain data and risk intelligence
    kicker: Width · Onchain data and risk intelligence, based in Asia
    poster: true
    titleSize: m
    title: For stablecoin risk,<br>Asia looks to Width
    lead: "**Width builds the onchain risk database for stablecoins.** Who an address belongs to, which addresses are a problem, and how the money got here, all kept as data you can check. Exchanges, wallets, payment firms, custodians and investigators use it to decide whether a USDT or USDC payment is safe to accept."
    ctas:
      - { label: Get access, href: /contact/ }
      - { label: See our method, href: "#story" }
    note: Free until 31 December 2028 · Console, API and MCP included
    stats:
      - { value: 200M, label: "labeled addresses, over 90% of them exchange addresses" }
      - { value: "428", label: "exchanges whose wallets we recognize" }
      - { value: 1.5M+, label: "API calls a week in production, November 2026" }
      - { value: "12", unit: yrs, label: "in KYC and financial compliance" }

  - type: thesis
    id: why-stablecoins
    kicker: Our view
    title: Stablecoins became payment rails. <em>Rules and risk followed.</em>
    lead: Stablecoins have moved from a trading tool to a channel for payments, settlement and cross-border transfers. Every institution that accepts them now has to answer the same question. Where did this money come from?
    events:
      - { date: "2023-08", text: "Singapore's MAS finalises its stablecoin regulatory framework", src: "Monetary Authority of Singapore (MAS)" }
      - { date: "2024-06", text: "The EU's MiCA rules for stablecoins start to apply", src: "European Banking Authority (EBA)" }
      - { date: "2025-06", text: "FATF reports that most onchain illicit activity now involves stablecoins", src: "FATF targeted update on virtual assets" }
      - { date: "2025-07", text: "The US GENIUS Act is signed, the first federal framework for payment stablecoins", src: "Signed into law on 18 July 2025" }
      - { date: "2025-08", text: "Hong Kong's Stablecoins Ordinance takes effect and issuers need a licence", src: "Hong Kong Monetary Authority (HKMA)" }
      - { date: "2026-07", text: "FATF's seventh update finds illicit use of stablecoins is still rising", src: "FATF targeted update on virtual assets" }
    claim:
      kicker: Width's choice
      title: Not every asset. <em>Stablecoins, in depth.</em>
      text: Who a USDT or USDC address belongs to, where its money came from and whether it ever received tainted funds. We turn each of these into data you can check. Keep your current tools for other assets.

  - type: atlas
    id: database
    kicker: What we build
    title: The onchain <em>risk database</em> for stablecoins
    lead: To decide whether a payment is safe to accept, you need to know three things. Who is on the other side, which addresses are a problem, and how the money got here. We keep all three as data.
    big: { value: "200", unit: M, label: labeled addresses, caption: "Illustration: each square stands for one million labeled addresses." }
    legend:
      - { key: ex, label: Exchange addresses, note: over 90% }
      - { key: risk, label: "Sanctions, issuer freezes, hacks, scams, mixers and other labels", note: updated continuously }
    layers:
      - { q: Who is on the other side?, title: Address labels, text: "200 million labeled addresses covering 428 exchanges. Because we recognize exchanges, their other users never count against you.", href: /products/intelligence/, link: Labels and intelligence }
      - { q: Which addresses are a problem?, title: Risk lists, text: "Our own sanctions data, plus labels for issuer freezes, hacks, scams and mixers, updated continuously. The FinCEN 9714 order became a built-in ruleset the day it was published.", href: /data/, link: Sanctions updates }
      - { q: How did the money get here?, title: Fund paths, text: "The time, amount and share of every hop can be checked, and tracing continues on the destination chain after a bridge. Tron and major EVM chains, as returned live by the API.", href: /chains/, link: Supported chains }
    foot: More than 1.5 million production calls a week read this one dataset.

  - type: story
    id: story
    kicker: "Our method · Connected doesn't mean tainted"
    title: Out at 10:02. <em>In at 10:05.</em>
    lead: The middle address paid your user at 10:02. The risky funds only reached it at 10:05. Money that left before it arrived cannot be the same money, yet connection-only screening still counts the path. DART checks the time and amount of every hop, and only counts money that actually reached you. That is how DART stops tainted stablecoins and clears everyone else.
    old:
      label: The connection approach
      q: Is this address connected to a risky one?
      points:
        - "**Ignores order**: paths where money left before it arrived still count"
        - "**Ignores size**: a trace amount can drag an address into high risk"
        - "**The further you trace, the more you connect**, and the review queue keeps growing"
      result: You get a score that is hard to explain
    new:
      label: The DART approach
      q: Did risky money actually reach this address, and how much?
      points:
        - "**A hop counts only if funds arrived before they left**. Paths that fail the time check are dropped"
        - "**Further hops need a bigger share**: 5% / 10% / 15% / 20% of risky funds by default at hops 2–5"
        - "**Serious risk is never missed**: direct contact with sanctions or terrorist financing above 10 USD is a hit, whatever its share"
      result: Every point maps to a rule and a path you can show an examiner

  - type: marks
    id: marks
    title: Three things <em>DART keeps apart</em>
    lead: Accurate, nothing serious missed, explainable.
    items:
      - { tag: Accurate, a: Connected, b: tainted, title: "Only money that could reach you counts.", text: "A hop counts only if funds arrived before they moved on. Distant links need a higher share of risky funds. Other exchanges' users never drag you in." }
      - { tag: Nothing serious missed, a: Fewer alerts, b: looser checks, title: "Severe risk always shows up.", text: "Direct contact with a sanctioned or terrorist-financing address is a hit from 10 USD up, whatever its share. Sanctioned exchanges are never exempt. Highlighted hits are listed on their own, never diluted by the score." }
      - { tag: Explainable, a: A score, b: an explanation, title: "Every decision has its evidence.", text: "Every point maps to a rule, a path, a hop, an amount and a share. Excluded paths show why. Each snapshot keeps the parameters and ruleset used, even if you change the rules later." }

  - type: showcase
    id: how
    title: Every point <em>shows its source</em>
    lead: "The score, the rules and paths behind it, and the controls to change it, all on one screen. Incomplete data is flagged on the result."

  - type: stack
    id: stack
    kicker: Our product · DART
    tone: alt
    title: One dataset, three layers, <em>one AI assistant</em>
    lead: Labels, screening verdicts and fund tracing all run on the same data and the same rules. The AI assistant does the legwork, and your team signs off.
    layers:
      - name: DART Trace
        role: Investigate
        text: Turn dozens of transfers into one money trail. Trace up to 500 transactions in one case, see where funds meet and where they sit now, and keep tracing across USDT0 and CCTP bridges.
        links:
          - { label: Fund tracing, href: /products/investigations/ }
          - { label: Law enforcement, href: /partners/lea/ }
      - name: DART Screen
        role: Decide
        text: Screen addresses, transactions and sanctions. 72 readable rules score hops, time order and share of risky funds from 0 to 100, with four verdicts — pass, review, EDD, block.
        links:
          - { label: Address screening (KYA), href: /products/kya/ }
          - { label: Transaction screening (KYT), href: /products/kyt/ }
          - { label: Sanctions screening, href: /products/sanctions/ }
          - { label: Rulesets and scoring, href: /products/rulesets/ }
      - name: DART Intel
        role: Know
        text: 200 million labeled addresses, over 90% of them exchange addresses, covering 428 exchanges. Our own sanctions database, plus issuer-freeze, hack, scam and mixer labels kept current. Labels from other EVM chains can count too.
        links:
          - { label: Labels and intelligence, href: /products/intelligence/ }
          - { label: Supported chains, href: /chains/ }
          - { label: Sanctions tracker, href: /data/ }
    copilot:
      name: DART Copilot
      role: AI assistant
      text: AI does the legwork. Your team signs off. Call DART over MCP from the AI tools you already use.
      points:
        - Start a screening in one sentence and get every result explained
        - Tune a ruleset and re-score the original task in about a second
        - "**Scores always come from the rules engine, never from a language model**, so the same input gives the same result"
      href: /products/copilot/
      link: Meet DART Copilot

  - type: cases
    eyebrow: In production
    kicker: Who uses it
    title: Teams already running on DART
    items:
      - icon: wallet
        tag: Wallet
        metric: 70,000+
        metricLabel: screenings a day, within a week of going live
        title: A leading self-custody wallet
        text: Went from its first call to over 70,000 screenings a day in under a week, with hop depth and other settings tuned to its own risk policy.
      - icon: users
        tag: Social · payments
        metric: Next day
        metricLabel: from their question to a live fix
        title: A Web3 social platform
        text: Screens every member transfer as part of a paid membership. When they found one address scoring differently across chains, all-chain labels went live the next day.
      - icon: lock
        tag: Custody · WaaS
        metric: 17,000–18,000
        metricLabel: screenings every working day
        title: A wallet and custody infrastructure provider
        text: Screens every deposit and withdrawal for its enterprise wallets, so its clients get KYA and KYT without buying their own.
    note: Customer names withheld. Figures from DART production data, November 2026.

  - type: audiences
    id: who
    eyebrow: Start with your business
    title: Use it where your business takes on risk
    lead: One data layer and one engine, set up for the exact points where your business takes on risk.
    items:
      - label: Exchanges
        title: Screen every deposit and withdrawal, and keep the review queue short
        text: Check where deposits came from and where withdrawals are going. Paths where money left before it arrived are dropped, and other exchanges' users never drag you in.
        points:
          - "**Deposits judged in time order**: only funds that arrived before they moved on count"
          - "**Exchange counterparties exempt by default**, except sanctioned or high-risk exchanges"
          - "**Separate rulesets for deposits and withdrawals**, each tuned on its own"
          - Every result carries its risk path and a snapshot, ready for your regulator
        href: /solutions/exchanges/
        link: Solutions for exchanges
      - label: Wallets
        title: Warn users before they send and after they receive
        text: Wallet users mostly hold USDT and USDC. One accurate warning at the moment of sending or receiving is the most direct protection a wallet can give.
        points:
          - "**Before send**: flag recipients tied to sanctions, terrorist financing or scams"
          - "**After receive**: alert users when incoming funds trace back to frozen, hacked or scam funds"
          - "**Few warnings, all meaningful**, so users still read them"
          - A leading self-custody wallet reached 70,000+ screenings a day within a week
        href: /solutions/wallets/
        link: Solutions for wallets
      - label: Payments & cards
        title: Keep tainted funds out of card schemes and fiat rails
        text: Screen the source of funds before a card top-up, an off-ramp or a merchant payout. When your bank or card scheme asks, every decision has evidence behind it.
        points:
          - "**Screen before funds land**: sanctions, issuer freezes, hacks and scams handled by tier"
          - "**Four verdicts, not block-all**: pass, review, enhanced due diligence, block"
          - "**One ruleset per banking partner** or card scheme"
          - Every screening is kept as a snapshot for reconciliation and audit
        href: /solutions/payments/
        link: Solutions for payments
      - label: Custody & WaaS
        title: KYA and KYT built in for every client you serve
        text: Every business on your platform needs deposit and withdrawal screening. Integrate DART once and your clients don't have to buy their own.
        points:
          - "**Every enterprise wallet screened automatically**, with rules and results kept per client"
          - "**Screen before you sweep**, so tainted funds never reach your main wallet"
          - A wallet and custody infrastructure provider screens 17,000–18,000 transfers every working day
          - Console, API and CSV batch share one account
        href: /solutions/custody/
        link: Solutions for custody
      - label: Law enforcement
        title: Turn dozens of transfers into one fund trail
        text: Put every transaction in a case into one trace, follow the funds across hops and chains, and see where the money sits now.
        points:
          - "**Up to 500 transactions in one case**, with the addresses where they meet and current balances"
          - "**Across chains**: USDT0 and USDC via Circle CCTP continue on the destination chain"
          - "**Case support**: our analysts write tracing reports for priority cases and prepare evidence for freeze requests"
          - Accounts open after agency verification. Every query is logged
        href: /partners/lea/
        link: Partner with us
      - label: Individuals
        title: Check an address before you receive USDT
        text: "The question OTC buyers, merchants and individuals ask most: is this address safe? And if my USDT was frozen, why?"
        points:
          - "**Address check**: paste an address, the chain and token are detected, and you get a three-level answer"
          - "**Freeze check**: has a stablecoin issuer frozen this address, and when"
          - We only report which public sources matched. We never label a person's address
        href: /check/
        link: About the address check

  - type: company
    id: company
    tone: alt
    kicker: About Width
    title: Twelve years in compliance, <em>now onchain</em>
    lead: "Width has worked in KYC and financial compliance for 12 years, with teams in Singapore, Hong Kong and Beijing. We build the data, the labels, the rules and the scoring ourselves. **Our goal is for every institution in Asia that accepts stablecoins to decide with Width data.**"
    ctas:
      - { label: About Width, href: /about/ }
      - { label: Trust center, href: /trust/ }
    facts:
      - { value: "12", unit: years, title: KYC and financial compliance, text: "The Width compliance platform also covers KYC and KYB, transaction monitoring, case management, list screening and the Travel Rule." }
      - { value: "3", unit: offices, title: Singapore · Hong Kong · Beijing, text: "Teams in three cities, close to our customers' compliance and engineering teams." }
      - { value: "3", unit: ISO certifications, title: "27001 · 27701 · 42001", text: "Certified for information security, privacy and AI management. A SOC 2 Type II audit is in progress." }
      - { value: "5", unit: kinds of institution, title: From exchanges to law enforcement, text: "Exchanges, wallets, payment firms, custodians and law enforcement all use the same data and engine." }

  - type: posts
    kicker: Research and briefs
    title: Latest research and DART Briefs
    limit: 3

  - type: cta
    eyebrow: See it on your own data
    title: Run it <em>next to your current tools</em>
    text: Nothing to switch off. Send us a batch of historical addresses or transactions (anonymized is fine) and judge the results yourself.
    points:
      - We return a result and risk path for each one, with **every difference from your current tools explained**
      - Stablecoins on DART, other assets stay where they are
      - Free until **31 December 2028**, with engineers on hand in a shared group
    ctas:
      - { label: Get access, href: /contact/ }
      - { label: Read the docs, href: /docs/ }
---
