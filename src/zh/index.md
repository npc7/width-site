---
layout: layouts/page.njk
bodyClass: home-v2
title: 稳定币风控，亚洲看 Width
fullTitle: Width｜稳定币风控，亚洲看 Width：链上稳定币风险数据库与 DART 风控引擎
description: Width 立足亚洲，专做稳定币风控。我们建链上稳定币风险数据库：2 亿已标注地址、自建制裁库、可核对的资金路径。交易所、钱包、支付公司、托管机构和执法机构用 DART 判断一笔 USDT、USDC 能不能收。
sections:
  - type: ledger
    eyebrow: WIDTH · 链上数据与风控
    kicker: Width · 立足亚洲的链上数据与风控公司
    poster: true
    title: 稳定币风控，<br>亚洲看 Width
    lead: "**Width 建的是链上稳定币风险数据库。** 地址是谁、哪些地址有问题、钱是怎么走过来的，我们都做成可以核对的数据。交易所、钱包、支付公司、托管机构和执法机构，用它判断一笔 USDT、USDC 能不能收。"
    ctas:
      - { label: 开通账号, href: /contact/ }
      - { label: 看我们的方法, href: "#story" }
    note: 接入即免费用到 2028 年 12 月 31 日 · 控制台、API、MCP 全部可用
    stats:
      - { value: "2", unit: 亿, label: 已标注地址，九成以上是交易所地址 }
      - { value: "428", unit: 家, label: 认得出钱包的交易所 }
      - { value: "150", unit: 万+, label: 每周生产环境 API 调用（2026 年 11 月） }
      - { value: "12", unit: 年, label: 做 KYC 与金融合规 }

  - type: thesis
    id: why-stablecoins
    kicker: 我们的判断
    title: 稳定币成了支付通道，<br><em>监管和风险都跟着来了</em>
    lead: 稳定币已经从交易工具变成支付、结算和跨境转账的通道。收稳定币的机构，都要回答同一个问题：这笔钱从哪来。
    events:
      - { date: "2023-08", text: "新加坡金管局公布稳定币监管框架", src: "新加坡金融管理局（MAS）" }
      - { date: "2024-06", text: "欧盟 MiCA 的稳定币规则开始适用", src: "欧洲银行管理局（EBA）" }
      - { date: "2025-06", text: "FATF：链上的非法活动，多数已经涉及稳定币", src: "FATF 虚拟资产定向更新报告" }
      - { date: "2025-07", text: "美国《GENIUS 法案》签署，首个联邦层面的支付稳定币框架", src: "2025 年 7 月 18 日签署成法" }
      - { date: "2025-08", text: "香港《稳定币条例》生效，发行法币稳定币须持牌", src: "香港金融管理局（HKMA）" }
      - { date: "2026-07", text: "FATF 第七次更新：稳定币被非法使用的情况仍在上升", src: "FATF 虚拟资产定向更新报告" }
    claim:
      kicker: Width 的选择
      title: 不求覆盖所有资产，<br><em>只把稳定币做深</em>
      text: USDT、USDC 的地址是谁、钱从哪来、有没有收过问题资金，我们一条一条做成可以核对的数据。其他资产，继续用你现在的工具。

  - type: atlas
    id: database
    kicker: 我们建的东西
    title: 链上稳定币<em>风险数据库</em>
    lead: 判断一笔钱能不能收，先要知道三件事：对方是谁，哪些地址有问题，钱是怎么走过来的。这三件事，我们都做成了数据。
    big: { value: "2", unit: 亿, label: 已标注地址, caption: 示意图：每格代表 100 万个已标注地址。 }
    legend:
      - { key: ex, label: 交易所地址, note: 九成以上 }
      - { key: risk, label: 制裁、发行方冻结、黑客、诈骗、混币等标签, note: 持续更新 }
    layers:
      - { q: 对方是谁, title: 地址标签, text: "2 亿已标注地址，认得出 428 家交易所。认得出交易所，交易所的其他用户才不会牵连你。", href: /products/intelligence/, link: 标签与情报 }
      - { q: 哪些地址有问题, title: 风险名单, text: "自建制裁库；发行方冻结、黑客、诈骗、混币等标签持续更新。FinCEN 9714 命令发布当天，对应的规则集就上线了。", href: /data/, link: 制裁动态 }
      - { q: 钱是怎么走过来的, title: 资金路径, text: "每一跳的时间、金额和占比都能核对，跨链后在目标链上接着追。覆盖 Tron 和主流 EVM 链，以接口实时返回为准。", href: /chains/, link: 支持的链 }
    foot: 每周 150 万次以上的生产调用，读的都是这一套数据。

  - type: story
    id: story
    kicker: 我们的方法 · 有关联，不等于收了问题资金
    title: 10:02 已转出，<br><em>10:05 才到账</em>
    lead: 中间地址 10:02 就把钱转给了你的用户，风险资金 10:05 才到它那里。钱还没到就先转出，这条路径不成立。只看有没有关联，它照样被算进来；DART 按时间和金额核对每一跳，只算真的流到你这里的钱。所以该拦的拦住，正常用户不误伤。
    old:
      label: 只看关联的做法
      q: 这个地址和风险地址有没有关联？
      points:
        - "**不看先后**：钱还没到就先转出的路径，也算进来"
        - "**不看多少**：一笔零头，也能把地址拖成高风险"
        - "**追得越远，关联越多**，复核队列越排越长"
      result: 结果是一个分数，很难说清为什么
    new:
      label: DART 的做法
      q: 风险资金有没有真的流到这里？流了多少？
      points:
        - "**每一跳先到账、后转出才算**，时序不成立的路径直接排除"
        - "**跳得越远，门槛越高**：第 2–5 跳的风险资金占比门槛默认 5% / 10% / 15% / 20%"
        - "**严重的不漏**：一跳内直接碰到制裁、恐怖融资，超过 10 美元就命中，不看占比"
      result: 每一分都对应一条规则、一条路径，拿给监管也说得清

  - type: marks
    id: marks
    title: DART 的<em>三个不等于</em>
    lead: 准、不漏、说得清，各对应一句。
    items:
      - { tag: 准, a: 有关联, b: 收了问题资金, title: "只算流得到你这里的钱", text: "每一跳先到账、后转出才算关联；跳得越远，风险资金占比门槛越高；交易所的其他用户不会牵连你。" }
      - { tag: 不漏, a: 误报少, b: 放得松, title: "严重的风险，一定看得见", text: "和制裁、恐怖融资地址一跳内直接往来，超过 10 美元就命中，不看占比；被制裁的交易所不豁免；重点关注的命中单独列出，不会被分数稀释。" }
      - { tag: 说得清, a: 有分数, b: 有依据, title: "每个结论，都拿得出依据", text: "每一分对应规则、路径、跳数、金额和占比，被排除的路径也写明原因。快照原样留存当时的参数和规则集，之后改规则也不影响。" }

  - type: showcase
    id: how
    title: 每一分，<em>都有出处</em>
    lead: "分数、分数背后的规则和路径，以及调整它的开关，都在同一个界面里。数据没读全时，结果会标明。"

  - type: stack
    id: stack
    kicker: 我们的产品 · DART
    tone: alt
    title: 一套数据，三层能力，<em>一个 AI 助手</em>
    lead: 从标签数据到筛查判定，再到资金追踪，DART 用的是同一套数据和规则；AI 助手帮你跑腿，最后由你签字。
    layers:
      - name: DART Trace
        role: 调查层
        text: 几十笔转账追成一条资金链：一个案子最多 500 笔交易一起追，看钱在哪汇合、现在停在哪；USDT0、CCTP 跨链后在目标链接着追。
        links:
          - { label: 资金追踪与调查, href: /products/investigations/ }
          - { label: 执法合作, href: /partners/lea/ }
      - name: DART Screen
        role: 判定层
        text: 地址、交易、制裁一次筛：72 条规则全部可读，按跳数、时序和风险资金占比打 0–100 分，分通过、复核、加强尽调、拦截四档。
        links:
          - { label: 地址筛查 KYA, href: /products/kya/ }
          - { label: 交易筛查 KYT, href: /products/kyt/ }
          - { label: 制裁筛查, href: /products/sanctions/ }
          - { label: 规则集与评分, href: /products/rulesets/ }
      - name: DART Intel
        role: 情报层
        text: 2 亿已标注地址，九成以上是交易所地址，认得出 428 家交易所；自建制裁库，发行方冻结、黑客、诈骗、混币等标签持续更新；其他 EVM 链上的标签也能一起算。
        links:
          - { label: 标签与情报, href: /products/intelligence/ }
          - { label: 支持的链, href: /chains/ }
          - { label: 制裁动态, href: /data/ }
    copilot:
      name: DART Copilot
      role: AI 助手
      text: AI 跑腿，合规官签字。在你已经在用的 AI 工具里，通过 MCP 直接调用 DART。
      points:
        - 用一句话发起筛查，结果逐条解释
        - 帮你改规则集，约 1 秒用原任务重新判定，前后对比
        - "**分数永远由规则引擎算，不由大模型算**，同样的输入得到同样的结果"
      href: /products/copilot/
      link: 了解 DART Copilot

  - type: cases
    eyebrow: 在生产环境
    kicker: 谁在用
    title: 已经在用 DART 的机构
    items:
      - icon: wallet
        tag: 钱包
        metric: 7 万次+
        metricLabel: 接入一周内的单日筛查量
        title: 某头部自托管钱包
        text: 从第一次调用到单日 7 万次以上用了不到一周。跳数等参数按他们自己的风控口径单独配置。
      - icon: users
        tag: 社交 · 支付
        metric: 第二天
        metricLabel: 提出问题到功能上线
        title: 某 Web3 社交平台
        text: 把收款、提款检测做进付费会员。他们发现同一地址在不同链上结果不一致，我们第二天就上线了全链标签。
      - icon: lock
        tag: 托管 · WaaS
        metric: 1.7–1.8 万次
        metricLabel: 工作日每天
        title: 某钱包与托管基础设施服务商
        text: 为旗下企业钱包的每笔充提做筛查，下游企业开箱即有 KYA / KYT，不用各自采购。
    note: 案例均匿名展示。数据来自 DART 生产环境，截至 2026 年 11 月。

  - type: audiences
    id: who
    eyebrow: 按你的业务看
    title: 你在哪个环节承担风险，就在哪里用
    lead: 同一套数据和引擎，按不同业务的风控节点给出不同的用法。
    items:
      - label: 交易所
        title: 充提都筛，复核队列只留真正要看的单子
        text: 充值看钱从哪来，提现看钱打到哪去。时序不成立的路径直接排除，别家交易所的用户不会牵连你。
        points:
          - "**充值按时序判断**：只算转出前已经到账的钱"
          - "**交易所对手方默认豁免**，被制裁或带高风险标签的交易所除外"
          - "**充值、提现分开两套规则集**，口径各自可调"
          - 每笔结果附命中路径和快照，监管检查时直接调出
        href: /solutions/exchanges/
        link: 看交易所方案
      - label: 钱包
        title: 转账前提醒，收款后预警
        text: 钱包用户手里主要是 USDT / USDC。在转账和收款两个节点给一句准确的提示，就是钱包能给用户最直接的保护。
        points:
          - "**转账前查收款地址**：命中制裁、恐怖融资、诈骗等来源时提示"
          - "**收款后查资金来源**：收到被冻结、黑客或诈骗资金时及时提醒，减少被连带冻结"
          - "**提示少而准**，用户才会认真看"
          - 某头部自托管钱包接入一周内，单日筛查量就到了 7 万次以上
        href: /solutions/wallets/
        link: 看钱包方案
      - label: 支付与U卡
        title: 问题资金不进卡组织和法币通道
        text: 充卡、入金、商户收款前先筛资金来源。合作银行和卡组织问起来，每一笔都有依据。
        points:
          - "**入金前筛查**：制裁、冻结、黑客、诈骗资金分档处置"
          - "**四档处置而不是一刀切**：通过、复核、加强尽调、拦截"
          - "**按合作银行、卡组织的要求**各配一套规则集"
          - 每次筛查留存快照，对账和审计直接调出
        href: /solutions/payments/
        link: 看支付方案
      - label: 托管与 WaaS
        title: 下游企业客户开箱即有 KYA / KYT
        text: 你服务的每一家企业都需要充提筛查。由你统一接入 DART，客户不用各自采购。
        points:
          - "**每个企业钱包的充提自动筛查**，规则和结果按客户分开"
          - "**归集前先筛**，问题资金不混进主钱包"
          - 某钱包与托管基础设施服务商工作日每天筛查 1.7–1.8 万次
          - 控制台、API、CSV 批量共用一个账号
        href: /solutions/custody/
        link: 看托管方案
      - label: 执法机构
        title: 几十笔转账，追成一条资金链
        text: 把一个案子里的所有交易放进同一个追踪，跨跳、跨链追资金去向，看清钱现在停在哪。
        points:
          - "**一个案子最多 500 笔交易一起追**，标出汇合地址和当前余额"
          - "**跨链续追**：USDT0、USDC（Circle CCTP）在目标链上接着追"
          - "**案件协助**：重点案件由分析师出追踪报告，配合冻结时提供证据包"
          - 机构身份核实后开通，每次查询都留痕
        href: /partners/lea/
        link: 看执法合作
      - label: 个人
        title: 收U之前，先查一下这个地址
        text: OTC 买家、商户、个人收款前最常问的一句话：这个地址安全吗？U 被冻了，又是为什么？
        points:
          - "**地址体检**：粘贴地址，自动识别链和币种，给出三档结论"
          - "**冻结自查**：地址有没有被稳定币发行方冻结、什么时候冻结的"
          - 只说命中了哪些公开来源，不给个人地址下定性
        href: /check/
        link: 了解个人地址体检

  - type: company
    id: company
    tone: alt
    kicker: 关于 Width
    title: 做了 12 年合规，<br><em>现在做到链上</em>
    lead: "Width 做 KYC 和金融合规 12 年，团队在新加坡、香港和北京。数据、标签、规则和评分都是自建的。**我们的目标：亚洲每一家收稳定币的机构，都用 Width 的数据做判断。**"
    ctas:
      - { label: 关于 Width, href: /about/ }
      - { label: 信任中心, href: /trust/ }
    facts:
      - { value: "12", unit: 年, title: KYC 与金融合规, text: "Width 合规平台同时提供 KYC / KYB、交易监控、案件管理、名单筛查和 Travel Rule。" }
      - { value: "3", unit: 地, title: 新加坡 · 香港 · 北京, text: "团队分布在三地，就近支持客户的合规和工程团队。" }
      - { value: "3", unit: 项 ISO 认证, title: "27001 · 27701 · 42001", text: "信息安全、隐私、AI 管理体系均已认证；SOC 2 Type II 审计进行中。" }
      - { value: "5", unit: 类机构, title: 从交易所到执法机构, text: "交易所、钱包、支付公司、托管机构和执法机构，用的是同一套数据和引擎。" }

  - type: posts
    kicker: 研究与快报
    title: 最新研究与 DART 快报
    limit: 3

  - type: cta
    eyebrow: 先试再说
    title: 和你现在的工具<em>并行跑一次</em>
    text: 不用停掉现有系统。给我们一批历史地址或交易，脱敏也可以，结果好不好你自己判断。
    points:
      - 逐条给出结果和命中路径，并附**与现有工具的差异说明**
      - 稳定币交给 DART，其他资产照旧
      - 接入即免费用到 **2028 年 12 月 31 日**，工程师直接在群里支持
    ctas:
      - { label: 开通账号, href: /contact/ }
      - { label: 看文档, href: /docs/ }
---
