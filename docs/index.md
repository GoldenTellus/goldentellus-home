<div class="gt-hero">
  <p class="gt-hero__eyebrow">GOLDENTELLUS · 金域</p>
  <h1 class="gt-hero__title">SNAO</h1>
  <p class="gt-hero__sub">Space-Native Agent Organization · 空间原生的 Agent 组织</p>
  <p class="gt-hero__lead">把「企业怎么治理 Agent、Agent 怎么把工作变成组织能力」<br>做成一套<strong>可替换、可审计</strong>的基础设施。</p>
  <p class="gt-hero__en">Governance &amp; precipitation infrastructure for enterprise AI agents — swappable, auditable, open-sourced.</p>
  <p class="gt-hero__actions">
    <a class="gt-btn gt-btn--primary" href="snao-overview.md">了解 SNAO →</a>
    <a class="gt-btn" href="capabilities.md">浏览能力库</a>
    <a class="gt-btn" href="https://github.com/GoldenTellus" target="_blank" rel="noopener">GitHub</a>
  </p>
</div>

## 四个设计支点

SNAO 的价值不在任何一项具体技术，而在两件外部技术替代不了的东西——以及让两者成立的工程支点。

<div class="gt-card-grid">
  <a class="gt-card" href="snao-overview.md">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3l7 3v5c0 4.4-3 8.4-7 9.8C8 19.4 5 15.4 5 11V6l7-3z"/><path d="M9.2 11.6l2 2 3.6-4"/></svg>
    </span>
    <span class="gt-card__title">治理 <em>Governance</em></span>
    <span class="gt-card__desc">谁能看什么、谁来决定、每一步可追溯。范围过滤发生在检索返回之前——「让模型别看」不算隔离。</span>
  </a>
  <a class="gt-card" href="snao-overview.md">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M4 7c0-1.7 3.6-3 8-3s8 1.3 8 3-3.6 3-8 3-8-1.3-8-3z"/><path d="M4 7v10c0 1.7 3.6 3 8 3s8-1.3 8-3V7"/><path d="M4 12c0 1.7 3.6 3 8 3s8-1.3 8-3"/></svg>
    </span>
    <span class="gt-card__title">沉淀 <em>Precipitation</em></span>
    <span class="gt-card__desc">工作过程产生知识候选与 Capability，经质量、权限、审批与生命周期管理后复用，而不是每次从零开始。</span>
  </a>
  <a class="gt-card" href="snao-overview.md">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="7" y="7" width="10" height="10" rx="2"/><path d="M12 3v4M12 17v4M3 12h4M17 12h4M5.6 5.6l2.8 2.8M15.6 15.6l2.8 2.8M18.4 5.6l-2.8 2.8M8.4 15.6l-2.8 2.8"/></svg>
    </span>
    <span class="gt-card__title">可插拔单元 <em>Pluggable Units</em></span>
    <span class="gt-card__desc">稳定内核只做确定性治理、不调用模型；LLM、Embedding、检索、执行器、渠道经版本化契约接入。外部实现越好，替换单元后 SNAO 越强。</span>
  </a>
  <a class="gt-card" href="snao-overview.md">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M20 12a8 8 0 1 1-2.3-5.6"/><path d="M20 3v4h-4"/><path d="M12 8v4l2.8 1.6"/></svg>
    </span>
    <span class="gt-card__title">飞轮 <em>Flywheel</em></span>
    <span class="gt-card__desc">使用 → 评分 → 推荐 → 提升：更多人用上好能力，好能力来自更多人的使用。人机协作只有一个入口——Task，人不是终点，而是并行执行者。</span>
  </a>
</div>

## Space：三层分离

<div class="gt-layers">
  <div class="gt-layer">
    <span class="gt-layer__tag">Context</span>
    <span class="gt-layer__name">数据所有权</span>
    <span class="gt-layer__desc">客户库、产品知识、财务记录、项目归档</span>
  </div>
  <div class="gt-layer">
    <span class="gt-layer__tag">Workspace</span>
    <span class="gt-layer__name">协作容器</span>
    <span class="gt-layer__desc">跨部门项目、临时工作区，引用 Context 而不拥有数据</span>
  </div>
  <div class="gt-layer">
    <span class="gt-layer__tag">Scope</span>
    <span class="gt-layer__name">权限边界</span>
    <span class="gt-layer__desc">按人、团队、Workspace 动态授予/撤销，决定 Bot 每次能检索到什么</span>
  </div>
</div>

!!! quote "公司大脑（Work Bot）"
    不预存知识，每次按提问方的有效范围**现场检索、现场过滤**；范围内的信息直接回答，范围外的信息向所有方发起授权。

## 从这里进入

<div class="gt-card-grid gt-card-grid--entries">
  <a class="gt-card" href="for-developers.md">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M8 6l-5 6 5 6M16 6l5 6-5 6M13.5 4l-3 16"/></svg>
    </span>
    <span class="gt-card__title">开发者</span>
    <span class="gt-card__desc">把能力用进你的项目：MCP、Claude Skill、OpenAPI、独立脚本——通用格式，无需 SNAO。</span>
    <span class="gt-card__link">Quick start →</span>
  </a>
  <a class="gt-card" href="for-enterprise.md">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M4 21V5a1 1 0 0 1 1-1h9a1 1 0 0 1 1 1v16M15 9h4a1 1 0 0 1 1 1v11M4 21h18"/><path d="M8 8h3M8 12h3M8 16h3"/></svg>
    </span>
    <span class="gt-card__title">企业</span>
    <span class="gt-card__desc">部署 SNAO：治理、审批流、知识沉淀与 Capability 萃取，把部署变成资产。</span>
    <span class="gt-card__link">Learn SNAO →</span>
  </a>
  <a class="gt-card" href="capabilities.md">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3l8 4.5v9L12 21l-8-4.5v-9L12 3z"/><path d="M12 12l8-4.5M12 12v9M12 12L4 7.5"/></svg>
    </span>
    <span class="gt-card__title">能力库</span>
    <span class="gt-card__desc">生产环境验证过的工具、技能、知识包与外部角色——只收真实部署，不收 demo。</span>
    <span class="gt-card__link">See catalog →</span>
  </a>
  <a class="gt-card" href="https://github.com/GoldenTellus/goldentellus-snao-school" target="_blank" rel="noopener">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M12 4L2 9l10 5 10-5-10-5z"/><path d="M6 11.5V16c0 1.7 2.7 3 6 3s6-1.3 6-3v-4.5"/></svg>
    </span>
    <span class="gt-card__title">SNAO 课程</span>
    <span class="gt-card__desc">12 讲交互式课程，装进 Claude Code 运行 <code>/snao-guide</code>，按你的角色调整视角。</span>
    <span class="gt-card__link">开始学习 →</span>
  </a>
  <a class="gt-card" href="https://github.com/GoldenTellus/goldentellus-capabilities/blob/main/CONTRIBUTING.md" target="_blank" rel="noopener">
    <span class="gt-card__icon" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M12 21c-4.4 0-8-3.6-8-8s3.6-8 8-8c2.9 0 5.4 1.6 6.8 3.9"/><path d="M12 8v8M8 12h8" opacity="0"/><path d="M17 17.5l2.5 2.5 4-4.5" transform="translate(-3 -2)"/></svg>
    </span>
    <span class="gt-card__title">贡献</span>
    <span class="gt-card__desc">有生产验证过的能力？脱敏、授权，然后把它变成 universal format 共享出去。</span>
    <span class="gt-card__link">Contribution guide →</span>
  </a>
</div>

## 循环：部署 → 萃取 → 开源

<div class="gt-cycle">
  <div class="gt-cycle__node"><b>企业部署</b><span>使用 SNAO 工作</span></div>
  <span class="gt-cycle__arrow" aria-hidden="true">→</span>
  <div class="gt-cycle__node"><b>知识沉淀</b><span>Execution logs → 候选</span></div>
  <span class="gt-cycle__arrow" aria-hidden="true">→</span>
  <div class="gt-cycle__node"><b>萃取脱敏</b><span>质量审查 · 去敏感化</span></div>
  <span class="gt-cycle__arrow" aria-hidden="true">→</span>
  <div class="gt-cycle__node"><b>开源复用</b><span>通用格式，无需 SNAO</span></div>
  <span class="gt-cycle__arrow gt-cycle__arrow--loop" aria-hidden="true">⟲</span>
</div>

## 不是什么

- **不是**「一个更聪明的聊天机器人」：没有治理与沉淀，就只是模型外壳。
- **不是**「把全公司数据交给模型」：检索前过滤、身份来自渠道、canonical 数据自持是硬约束。
- **不是**绑定某一个模型或 Agent 框架：执行器、模型、检索、渠道都可替换。

## 当前状态

| | |
|---|---|
| **Capabilities** | 0 published — first batch in progress |
| **Deployments** | 0 production — platform in development |
| **形态** | 单租户、单 Mac 一体机（appliance）；多租户在设计与实现中 |

这是一个 **building in public** 的项目：路线图、架构与标准先于第一个部署公开。在 [GitHub](https://github.com/GoldenTellus) 上关注进度。