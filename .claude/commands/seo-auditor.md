# SEO Auditor

Run a comprehensive SEO audit on a page or content file.

**Usage:** `/seo-auditor <url-or-file>`

## Audit Areas

### Technical SEO
- Page speed and Core Web Vitals (LCP, FID, CLS)
- Mobile responsiveness
- HTTPS and canonical tags
- Robots.txt and sitemap.xml
- Structured data (JSON-LD schema markup)
- Crawlability and indexability

### On-Page SEO
- Title tag (50-60 characters, includes primary keyword)
- Meta description (150-160 characters, compelling CTA)
- H1 tag presence and keyword usage
- H2/H3 heading structure
- Keyword density and semantic relevance
- Internal and external linking
- Image alt text

### Content Quality
- Word count vs. top-ranking competitors
- Readability score (target: Flesch-Kincaid grade 8-10)
- Content freshness and update frequency
- E-E-A-T signals (Experience, Expertise, Authoritativeness, Trustworthiness)

### AI SEO (AEO/GEO/LLMO)
- Answer Engine Optimization — direct answers to likely queries
- Generative Engine Optimization — content optimized for AI summaries
- LLM Mention Optimization — brand mentions in AI-generated content

## Output Format

```
SEO Audit Report
================
URL: <target>
Date: <date>
Overall Score: XX/100

Critical Issues (fix immediately):
- [ ] Issue 1
- [ ] Issue 2

High Priority:
- [ ] Issue 3

Recommendations:
- [ ] Improvement 1
```

## Pass Criteria

Score ≥ 80/100 with no critical issues.
