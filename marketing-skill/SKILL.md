---
name: "marketing-skills"
description: "44 production-ready marketing skills for Claude Code, Codex, Gemini CLI, Cursor, OpenClaw. 7 specialized pods: Content, SEO, CRO, Channels, Growth, Intelligence, Sales."
version: 1.1.0
author: Alireza Rezvani
license: MIT
tags:
  - marketing
  - seo
  - cro
  - content
  - growth
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Marketing Skills

44 production-ready marketing skills organized across 7 specialized pods.

## Quick Start

### Claude Code
```
/read marketing-skill/content-strategy/SKILL.md
```

### Codex CLI
```bash
npx agent-skills-cli add alirezarezvani/claude-skills/marketing-skill
```

## Skills by Pod

### Content Pod (8 skills)
| Skill | Folder | Focus |
|-------|--------|-------|
| Copywriting | `copywriting/` | Persuasive copy, brand voice |
| Content Strategy | `content-strategy/` | Calendars, topic clusters, keyword strategy |
| Content Production | `content-production/` | Blog posts, articles, long-form guides |
| Content Creator | `content-creator/` | Deprecated → routes to content-production or content-strategy |
| Content Humanizer | `content-humanizer/` | Detect and rewrite AI-generated patterns |
| Copy Editing | `copy-editing/` | Grammar, style, consistency |
| Social Content | `social-content/` | Platform-specific social posts |
| Brand Guidelines | `brand-guidelines/` | Brand voice, tone, visual identity |

### SEO Pod (5 skills)
| Skill | Folder | Focus |
|-------|--------|-------|
| SEO Audit | `seo-audit/` | Technical SEO, on-page, backlinks |
| AI SEO | `ai-seo/` | AEO/GEO/LLMO optimization |
| Schema Markup | `schema-markup/` | JSON-LD structured data |
| Programmatic SEO | `programmatic-seo/` | Template-driven SEO at scale |
| Site Architecture | `site-architecture/` | Information architecture, silo structure |

### CRO Pod (6 skills)
| Skill | Folder | Focus |
|-------|--------|-------|
| A/B Test Setup | `ab-test-setup/` | Hypothesis, variant design, statistical power |
| Form CRO | `form-cro/` | Form optimization, friction reduction |
| Popup CRO | `popup-cro/` | Exit-intent, trigger logic |
| Signup Flow CRO | `signup-flow-cro/` | Onboarding funnel optimization |
| Onboarding CRO | `onboarding-cro/` | Activation, time-to-value |
| Page CRO | `page-cro/` | Landing page and product page optimization |
| Paywall Upgrade CRO | `paywall-upgrade-cro/` | Upgrade prompts, pricing page |

### Channels Pod (5 skills)
| Skill | Folder | Focus |
|-------|--------|-------|
| Email Sequence | `email-sequence/` | Nurture, onboarding, win-back sequences |
| Social Media Manager | `social-media-manager/` | Multi-platform content management |
| Social Media Analyzer | `social-media-analyzer/` | Performance analysis, benchmarking |
| Paid Ads | `paid-ads/` | Google Ads, Meta Ads, targeting |
| Cold Email | `cold-email/` | Outbound prospecting sequences |
| X/Twitter Growth | `x-twitter-growth/` | Twitter/X audience building |

### Growth Pod (4 skills)
| Skill | Folder | Focus |
|-------|--------|-------|
| Launch Strategy | `launch-strategy/` | Product launch planning |
| Referral Program | `referral-program/` | Viral loops, referral mechanics |
| Free Tool Strategy | `free-tool-strategy/` | Lead magnet tools |
| Churn Prevention | `churn-prevention/` | Retention, win-back campaigns |

### Intelligence Pod (4 skills)
| Skill | Folder | Focus |
|-------|--------|-------|
| Competitor Alternatives | `competitor-alternatives/` | "vs" and "alternative" pages |
| Marketing Psychology | `marketing-psychology/` | Behavioral triggers, persuasion |
| Analytics Tracking | `analytics-tracking/` | GA4, Mixpanel, event taxonomy |
| Campaign Analytics | `campaign-analytics/` | Attribution, ROI measurement |
| Marketing Ideas | `marketing-ideas/` | Brainstorming, ideation |
| Marketing Context | `marketing-context/` | Market positioning foundation |
| Marketing Ops | `marketing-ops/` | MarTech stack, automation |

### Sales & GTM Pod (2 skills)
| Skill | Folder | Focus |
|-------|--------|-------|
| Pricing Strategy | `pricing-strategy/` | Pricing models, value metrics |
| Marketing Strategy PMM | `marketing-strategy-pmm/` | Go-to-market, positioning |
| Marketing Demand Acquisition | `marketing-demand-acquisition/` | Demand gen, pipeline |
| Prompt Engineer Toolkit | `prompt-engineer-toolkit/` | Marketing prompt templates |
| App Store Optimization | `app-store-optimization/` | ASO for iOS/Android |
| Video Content Strategist | `video-content-strategist/` | YouTube, short-form video |
| Ad Creative | `ad-creative/` | Ad copy, creative briefs |

## Python Tools

27 scripts, all stdlib-only:
```bash
python3 seo-audit/scripts/seo_analyzer.py --help
python3 ab-test-setup/scripts/ab_test_calculator.py --help
```

## Rules

- Load only the specific skill SKILL.md you need
- Use Python tools for metrics and analysis, not manual estimates
