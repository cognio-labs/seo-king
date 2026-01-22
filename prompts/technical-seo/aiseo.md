# Technical AI SEO: Implementation Guide for LLM & Generative Search Visibility

> Comprehensive technical requirements, configurations, and implementation guides for optimizing your website for AI-powered search engines and LLMs.

---

## Table of Contents

1. [Understanding AI Crawlers & Indexing](#understanding-ai-crawlers--indexing)
2. [robots.txt for AI Bots](#robotstxt-for-ai-bots)
3. [llms.txt Implementation](#llmstxt-implementation)
4. [Schema Markup for AI](#schema-markup-for-ai)
5. [HTML Structure for LLM Parsing](#html-structure-for-llm-parsing)
6. [Content Accessibility for AI](#content-accessibility-for-ai)
7. [API & Structured Data Feeds](#api--structured-data-feeds)
8. [Next.js Implementation for AI SEO](#nextjs-implementation-for-ai-seo)
9. [WordPress Implementation for AI SEO](#wordpress-implementation-for-ai-seo)
10. [Monitoring AI Visibility](#monitoring-ai-visibility)
11. [Technical AI SEO Checklist](#technical-ai-seo-checklist)

---

## Understanding AI Crawlers & Indexing

### How AI Systems Access Your Content

AI-powered search engines and LLMs access your content through multiple channels:

```
┌─────────────────────────────────────────────────────────────┐
│                    AI Content Discovery                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Direct Crawling (Real-time)                             │
│     └── AI-specific bots fetch pages during inference       │
│                                                              │
│  2. Training Data (Historical)                              │
│     └── Common Crawl, web archives used in model training   │
│                                                              │
│  3. Retrieval-Augmented Generation (RAG)                    │
│     └── Real-time web search during response generation     │
│                                                              │
│  4. Structured Data Parsing                                 │
│     └── Schema.org markup extracted and understood          │
│                                                              │
│  5. API Access                                              │
│     └── Direct data feeds for partner integrations          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Known AI Crawler User Agents

| User Agent | Organization | Purpose |
|------------|--------------|---------|
| `GPTBot` | OpenAI | ChatGPT web browsing |
| `ChatGPT-User` | OpenAI | ChatGPT user-initiated browsing |
| `ClaudeBot` | Anthropic | Claude web access |
| `Claude-Web` | Anthropic | Claude web browsing |
| `Anthropic-AI` | Anthropic | General Anthropic crawling |
| `PerplexityBot` | Perplexity | Perplexity AI search |
| `Google-Extended` | Google | Gemini/AI training opt-out |
| `Googlebot` | Google | Traditional + AI Overviews |
| `Bingbot` | Microsoft | Bing + Copilot |
| `cohere-ai` | Cohere | Cohere AI crawling |
| `facebookexternalhit` | Meta | Meta AI features |
| `Bytespider` | ByteDance | TikTok AI features |
| `CCBot` | Common Crawl | Training data collection |
| `Diffbot` | Diffbot | Knowledge graph building |
| `Applebot` | Apple | Siri/Apple AI |

### The AI Indexing Difference

**Traditional SEO:** Index → Rank → Display link
**AI SEO:** Access → Understand → Synthesize → Cite (maybe)

AI systems don't maintain a traditional "index." They:
1. Access content when needed (real-time or cached)
2. Parse and understand the content semantically
3. Synthesize information from multiple sources
4. Generate responses that may or may not cite sources

---

## robots.txt for AI Bots

### Strategy Decision: Allow or Block?

**Arguments for ALLOWING AI crawlers:**
- Your content can be cited in AI responses
- Increased visibility to AI-first users
- Potential traffic from AI-driven discovery
- Future-proofing as AI search grows

**Arguments for BLOCKING AI crawlers:**
- Protect content from AI training
- Maintain exclusive content value
- Copyright and licensing concerns
- Prefer traditional traffic channels

**Recommendation for most businesses:** Allow AI crawlers for better visibility.

### Comprehensive robots.txt Configuration

```
# ============================================
# robots.txt with AI Crawler Configuration
# ============================================

# Default rule - allow all
User-agent: *
Allow: /
Disallow: /api/
Disallow: /admin/
Disallow: /private/
Disallow: /checkout/
Disallow: /account/

# Traditional Search Engines
User-agent: Googlebot
Allow: /
Crawl-delay: 1

User-agent: Bingbot
Allow: /
Crawl-delay: 2

# ============================================
# AI CRAWLER CONFIGURATION
# ============================================

# OpenAI - ChatGPT
User-agent: GPTBot
Allow: /
# Disallow sensitive sections even for AI
Disallow: /api/
Disallow: /admin/

User-agent: ChatGPT-User
Allow: /
Disallow: /api/
Disallow: /admin/

# Anthropic - Claude
User-agent: ClaudeBot
Allow: /
Disallow: /api/
Disallow: /admin/

User-agent: Claude-Web
Allow: /

User-agent: Anthropic-AI
Allow: /

# Perplexity
User-agent: PerplexityBot
Allow: /
Disallow: /api/
Disallow: /admin/

# Google AI (Gemini/Bard training - separate from Googlebot)
# Comment out to allow training, uncomment to block
# User-agent: Google-Extended
# Disallow: /

# Cohere
User-agent: cohere-ai
Allow: /

# Apple AI/Siri
User-agent: Applebot
Allow: /

# Meta AI
User-agent: facebookexternalhit
Allow: /

# Common Crawl (training data collection)
# Many recommend allowing for AI training inclusion
User-agent: CCBot
Allow: /

# ============================================
# BLOCK BAD/UNWANTED BOTS
# ============================================

User-agent: AhrefsBot
Crawl-delay: 10

User-agent: SemrushBot
Crawl-delay: 10

# ============================================
# SITEMAPS
# ============================================

Sitemap: https://example.com/sitemap.xml
Sitemap: https://example.com/sitemap-pages.xml
Sitemap: https://example.com/sitemap-posts.xml
```

### Blocking Specific AI Crawlers (If Needed)

```
# To BLOCK OpenAI from using your content
User-agent: GPTBot
Disallow: /

User-agent: ChatGPT-User
Disallow: /

# To BLOCK Google AI training while allowing search
User-agent: Google-Extended
Disallow: /

# To BLOCK Anthropic
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Anthropic-AI
Disallow: /
```

### robots.txt Testing

Verify your configuration works:
1. Use Google's robots.txt Tester (Search Console)
2. Test with online validators
3. Monitor server logs for crawler access

---

## llms.txt Implementation

### What is llms.txt?

The `llms.txt` file is an emerging standard (not yet universally adopted) that helps LLMs understand your site structure and content at inference time.

**Location:** `https://yourdomain.com/llms.txt`

### llms.txt Specification

The file uses Markdown format:

```markdown
# [Project/Company Name]

> [Brief description - 1-2 sentences explaining what your site/product does]

## [Section Name]

Optional description of this section.

- [Link Title](url): Brief description of what this page contains
- [Link Title](url): Brief description

## [Another Section]

- [Link Title](url): Description
```

### Complete llms.txt Example

```markdown
# Acme Software

> Acme Software provides project management tools for remote teams, helping over 10,000 companies coordinate work across time zones.

## Product Documentation

Essential guides for using our platform.

- [Getting Started Guide](/docs/getting-started): Complete setup walkthrough for new users
- [API Reference](/docs/api): Full API documentation with examples
- [Integrations](/docs/integrations): Connect Acme with 50+ other tools
- [Pricing](/pricing): Plans starting at $10/month per user

## Company Information

Background about Acme Software.

- [About Us](/about): Our mission, team, and company history
- [Contact](/contact): Sales, support, and partnership inquiries
- [Careers](/careers): Current job openings

## Blog & Resources

Insights on remote work and project management.

- [Blog](/blog): Latest articles on productivity and team management
- [Case Studies](/case-studies): How companies use Acme to improve efficiency
- [Webinars](/resources/webinars): Recorded sessions and upcoming events

## Legal

- [Terms of Service](/legal/terms): Usage terms and conditions
- [Privacy Policy](/legal/privacy): How we handle user data
- [Security](/security): Our security practices and certifications

## Support

- [Help Center](/help): Searchable knowledge base
- [Status Page](https://status.acme.com): System status and uptime
- [Community Forum](/community): User discussions and tips
```

### llms.txt for Different Site Types

**SaaS Product:**
```markdown
# [Product Name]

> [One-line product description]

## Features
- [Feature 1](/features/feature-1): Description
- [Feature 2](/features/feature-2): Description

## Pricing
- [Pricing Page](/pricing): Plans and pricing details

## Documentation
- [Docs Home](/docs): Technical documentation
- [API Reference](/docs/api): API documentation

## Company
- [About](/about): Company information
- [Blog](/blog): Latest updates
```

**E-commerce:**
```markdown
# [Store Name]

> [Store description and unique value proposition]

## Products
- [All Products](/products): Browse our catalog
- [New Arrivals](/products/new): Latest additions
- [Best Sellers](/products/best-sellers): Most popular items
- [Sale](/sale): Current discounts

## Categories
- [Category 1](/category-1): Description
- [Category 2](/category-2): Description

## Shopping Info
- [Shipping](/shipping): Delivery information
- [Returns](/returns): Return policy
- [Size Guide](/size-guide): Sizing information

## Support
- [Contact Us](/contact): Customer service
- [FAQ](/faq): Common questions
- [Track Order](/track): Order tracking
```

**Content/Media Site:**
```markdown
# [Publication Name]

> [Publication description and editorial focus]

## Topics
- [Technology](/topics/technology): Tech news and analysis
- [Business](/topics/business): Business and finance coverage
- [Science](/topics/science): Science and research

## Content Types
- [News](/news): Breaking stories
- [Analysis](/analysis): Deep dives
- [Opinion](/opinion): Commentary and editorials
- [Podcasts](/podcasts): Audio content

## About
- [About Us](/about): Our mission and team
- [Editorial Guidelines](/guidelines): Our standards
- [Contact](/contact): Tips and inquiries
```

### llms.txt Best Practices

1. **Keep it concise:** LLMs have context limits
2. **Use clear descriptions:** Help AI understand page purpose
3. **Prioritize important pages:** List most valuable content first
4. **Update regularly:** Keep URLs and descriptions current
5. **Use absolute URLs:** When linking to subdomains or external resources
6. **Include llms-full.txt:** For detailed content (optional)

### Extended llms-full.txt

For larger sites, consider an `llms-full.txt` with more detail:

```markdown
# Acme Software - Extended Information

> Complete reference for AI systems accessing Acme Software content.

## Product Overview

Acme Software is a project management platform founded in 2020...

[Extended content with key facts, features, differentiators]

## Key Statistics

- Founded: 2020
- Customers: 10,000+ companies
- Team size: 150 employees
- Headquarters: San Francisco, CA

## Detailed Documentation Links

[Comprehensive list of all documentation pages]
```

### Current Adoption Status (2025)

**Reality check:** As of 2025, most AI crawlers don't actively honor llms.txt yet. However:
- Implementation is low-risk and low-effort
- May become standard as the specification matures
- Shows forward-thinking technical implementation
- Some AI systems may begin honoring it

---

## Schema Markup for AI

### Why Schema Matters More for AI

LLMs benefit from structured data because:
- Clearly defines entities and relationships
- Provides machine-readable facts
- Helps verify information accuracy
- Enables precise extraction

Research shows: **Proper schema increases AI citations by 28%**

### Priority Schema Types for AI Visibility

#### 1. Organization Schema (Essential)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Your Company Name",
  "alternateName": ["Company Nickname", "Abbreviation"],
  "url": "https://example.com",
  "logo": {
    "@type": "ImageObject",
    "url": "https://example.com/logo.png",
    "width": 600,
    "height": 60
  },
  "description": "Brief description of what your company does",
  "foundingDate": "2020-01-15",
  "founders": [
    {
      "@type": "Person",
      "name": "Founder Name"
    }
  ],
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main St",
    "addressLocality": "San Francisco",
    "addressRegion": "CA",
    "postalCode": "94105",
    "addressCountry": "US"
  },
  "contactPoint": [
    {
      "@type": "ContactPoint",
      "telephone": "+1-555-555-5555",
      "contactType": "customer service",
      "availableLanguage": ["English"]
    },
    {
      "@type": "ContactPoint",
      "telephone": "+1-555-555-5556",
      "contactType": "sales"
    }
  ],
  "sameAs": [
    "https://twitter.com/yourcompany",
    "https://linkedin.com/company/yourcompany",
    "https://github.com/yourcompany",
    "https://www.youtube.com/@yourcompany"
  ],
  "numberOfEmployees": {
    "@type": "QuantitativeValue",
    "value": 150
  }
}
```

#### 2. FAQPage Schema (High AI Impact)

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is [Your Product]?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Direct, comprehensive answer that can be quoted by AI systems. Include key facts and statistics where relevant."
      }
    },
    {
      "@type": "Question",
      "name": "How much does [Your Product] cost?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Pricing starts at $X/month for the Basic plan. Professional plans are $Y/month, and Enterprise pricing is custom. All plans include [key features]."
      }
    },
    {
      "@type": "Question",
      "name": "How does [Your Product] compare to [Competitor]?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Detailed comparison with specific differentiators."
      }
    }
  ]
}
```

#### 3. Article Schema with Author

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Article Title",
  "description": "Brief article summary",
  "image": {
    "@type": "ImageObject",
    "url": "https://example.com/article-image.jpg",
    "width": 1200,
    "height": 630
  },
  "author": {
    "@type": "Person",
    "name": "Author Name",
    "url": "https://example.com/author/name",
    "jobTitle": "Senior Developer",
    "worksFor": {
      "@type": "Organization",
      "name": "Your Company"
    },
    "sameAs": [
      "https://twitter.com/authorhandle",
      "https://linkedin.com/in/authorname"
    ]
  },
  "publisher": {
    "@type": "Organization",
    "name": "Your Company",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "datePublished": "2025-01-15T08:00:00+00:00",
  "dateModified": "2025-01-20T10:30:00+00:00",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://example.com/article-url"
  },
  "keywords": ["keyword1", "keyword2", "keyword3"],
  "articleSection": "Technology",
  "wordCount": 2500
}
```

#### 4. Product Schema

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Product Name",
  "description": "Detailed product description",
  "image": [
    "https://example.com/product-1.jpg",
    "https://example.com/product-2.jpg"
  ],
  "brand": {
    "@type": "Brand",
    "name": "Brand Name"
  },
  "sku": "PROD-123",
  "mpn": "MPN-456",
  "category": "Electronics > Computers",
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/product",
    "priceCurrency": "USD",
    "price": "99.99",
    "priceValidUntil": "2025-12-31",
    "availability": "https://schema.org/InStock",
    "seller": {
      "@type": "Organization",
      "name": "Your Store"
    }
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "bestRating": "5",
    "worstRating": "1",
    "ratingCount": "234",
    "reviewCount": "89"
  },
  "review": [
    {
      "@type": "Review",
      "author": {
        "@type": "Person",
        "name": "Reviewer Name"
      },
      "datePublished": "2025-01-10",
      "reviewRating": {
        "@type": "Rating",
        "ratingValue": "5"
      },
      "reviewBody": "Excellent product, highly recommended!"
    }
  ]
}
```

#### 5. SoftwareApplication Schema (for SaaS)

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Your App Name",
  "description": "Comprehensive description of your software",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web, iOS, Android",
  "offers": {
    "@type": "AggregateOffer",
    "lowPrice": "0",
    "highPrice": "99",
    "priceCurrency": "USD",
    "offerCount": "4"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.7",
    "ratingCount": "1500"
  },
  "featureList": [
    "Feature 1 description",
    "Feature 2 description",
    "Feature 3 description"
  ],
  "screenshot": [
    "https://example.com/screenshot1.png",
    "https://example.com/screenshot2.png"
  ]
}
```

#### 6. HowTo Schema

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to [Accomplish Task]",
  "description": "Brief overview of what this guide covers",
  "totalTime": "PT30M",
  "estimatedCost": {
    "@type": "MonetaryAmount",
    "currency": "USD",
    "value": "0"
  },
  "supply": [
    {
      "@type": "HowToSupply",
      "name": "Required item 1"
    }
  ],
  "tool": [
    {
      "@type": "HowToTool",
      "name": "Required tool 1"
    }
  ],
  "step": [
    {
      "@type": "HowToStep",
      "name": "Step 1 Title",
      "text": "Detailed step 1 instructions",
      "image": "https://example.com/step1.jpg",
      "url": "https://example.com/guide#step1"
    },
    {
      "@type": "HowToStep",
      "name": "Step 2 Title",
      "text": "Detailed step 2 instructions",
      "image": "https://example.com/step2.jpg",
      "url": "https://example.com/guide#step2"
    }
  ]
}
```

### Schema Implementation Best Practices

1. **Use JSON-LD format** (Google's preference)
2. **Place in `<head>` or end of `<body>`**
3. **Validate before deployment** (Google Rich Results Test)
4. **Keep data accurate and updated**
5. **Don't include hidden or deceptive data**
6. **Match schema to visible page content**

---

## HTML Structure for LLM Parsing

### Semantic HTML for AI Understanding

LLMs parse HTML structure to understand content hierarchy:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Page Title | Brand Name</title>
  <meta name="description" content="Compelling description">

  <!-- Canonical -->
  <link rel="canonical" href="https://example.com/page-url">

  <!-- Schema markup -->
  <script type="application/ld+json">
    { /* Schema here */ }
  </script>
</head>
<body>
  <header>
    <nav aria-label="Main navigation">
      <!-- Navigation -->
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h1>Main Page Title with Primary Keyword</h1>
        <p class="subtitle">Supporting description</p>

        <div class="meta">
          <time datetime="2025-01-15">January 15, 2025</time>
          <address rel="author">
            By <a href="/author/name">Author Name</a>,
            <span>Job Title at Company</span>
          </address>
        </div>
      </header>

      <section id="introduction">
        <p><strong>Key takeaway or answer in first paragraph.</strong>
        This helps AI systems quickly identify the main point.</p>
      </section>

      <section id="main-topic">
        <h2>Section Heading (Often a Question)</h2>
        <p>Direct answer followed by supporting details...</p>

        <h3>Subsection</h3>
        <p>More detailed information...</p>

        <!-- Structured data presentation -->
        <table>
          <caption>Comparison Table Title</caption>
          <thead>
            <tr>
              <th>Feature</th>
              <th>Option A</th>
              <th>Option B</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Feature 1</td>
              <td>Value A1</td>
              <td>Value B1</td>
            </tr>
          </tbody>
        </table>
      </section>

      <section id="faq">
        <h2>Frequently Asked Questions</h2>

        <div class="faq-item" itemscope itemprop="mainEntity" itemtype="https://schema.org/Question">
          <h3 itemprop="name">Question text here?</h3>
          <div itemscope itemprop="acceptedAnswer" itemtype="https://schema.org/Answer">
            <p itemprop="text">Direct answer to the question.</p>
          </div>
        </div>
      </section>

      <footer>
        <p>Last updated: <time datetime="2025-01-20">January 20, 2025</time></p>
      </footer>
    </article>
  </main>

  <aside>
    <!-- Related content, not main content -->
  </aside>

  <footer>
    <!-- Site footer -->
  </footer>
</body>
</html>
```

### Key HTML Elements for AI

| Element | Purpose | AI Benefit |
|---------|---------|------------|
| `<article>` | Self-contained content | Identifies main content |
| `<section>` | Thematic grouping | Understands content structure |
| `<h1>-<h6>` | Heading hierarchy | Grasps topic structure |
| `<p>` | Paragraphs | Identifies text blocks |
| `<ul>/<ol>` | Lists | Easy extraction of items |
| `<table>` | Tabular data | Structured data extraction |
| `<blockquote>` | Quotations | Identifies quotable content |
| `<time>` | Dates/times | Understands freshness |
| `<address>` | Contact/author info | Author attribution |
| `<figure>/<figcaption>` | Images with captions | Image context |

### Content Structure Patterns

**Answer-First Pattern:**
```html
<section>
  <h2>What is [Topic]?</h2>
  <p><strong>[Topic] is [direct definition].</strong>
  Additional context and details follow...</p>
</section>
```

**List-Based Pattern:**
```html
<section>
  <h2>Top 5 [Things]</h2>
  <ol>
    <li>
      <strong>Item Name</strong>: Description with key facts.
    </li>
    <li>
      <strong>Item Name</strong>: Description with key facts.
    </li>
  </ol>
</section>
```

**Comparison Pattern:**
```html
<section>
  <h2>[Product A] vs [Product B]: Which is Better?</h2>
  <p><strong>Quick Answer:</strong> [Product A] is better for X, while [Product B] excels at Y.</p>

  <table>
    <thead>
      <tr><th>Feature</th><th>Product A</th><th>Product B</th></tr>
    </thead>
    <tbody>
      <!-- Comparison data -->
    </tbody>
  </table>
</section>
```

---

## Content Accessibility for AI

### Ensuring Content is Crawlable

**Avoid:**
- Content loaded only via JavaScript after page load
- Content behind login walls (without alternative)
- Infinite scroll without proper pagination
- Content in images without alt text
- PDF-only content without HTML alternative

**Best Practices:**

```html
<!-- Good: Content in HTML -->
<p>Product costs $99 per month with these features...</p>

<!-- Bad: Content only in JavaScript -->
<div id="pricing"></div>
<script>
  document.getElementById('pricing').innerHTML = getPricing();
</script>
```

### Server-Side Rendering Importance

For AI crawlers to see your content:

```javascript
// Next.js - Server Component (Good for AI)
export default async function Page() {
  const data = await fetchData(); // Runs on server
  return <div>{data.content}</div>; // HTML sent to crawler
}

// Client Component (May not be seen by AI)
'use client'
export default function Page() {
  const [data, setData] = useState(null);
  useEffect(() => {
    fetchData().then(setData); // Runs after page load
  }, []);
  return <div>{data?.content}</div>; // Empty for crawlers
}
```

### Handling JavaScript-Dependent Content

If you must use client-side rendering:

1. **Implement SSR/SSG for important content**
2. **Use `<noscript>` fallbacks:**
```html
<noscript>
  <p>This page requires JavaScript. Please enable JavaScript or
  visit our <a href="/text-version">text-only version</a>.</p>
</noscript>
```

3. **Prerender for crawlers** (using services like Prerender.io)

### Image Accessibility

```html
<!-- Comprehensive image optimization for AI -->
<figure>
  <img
    src="product-dashboard.webp"
    alt="Product dashboard showing analytics with 3 key metrics: conversion rate at 4.2%, revenue at $45,000, and 1,200 active users"
    width="1200"
    height="630"
    loading="lazy"
  >
  <figcaption>
    Figure 1: Dashboard overview displaying real-time analytics.
    The conversion rate metric (4.2%) exceeds industry average of 2.5%.
  </figcaption>
</figure>
```

**Alt text best practices for AI:**
- Be descriptive and specific
- Include key data points visible in image
- Describe charts/graphs with actual values
- Keep under 125 characters when possible

---

## API & Structured Data Feeds

### Creating AI-Friendly Data Endpoints

For products, consider providing structured data feeds:

```javascript
// /api/products.json
{
  "lastUpdated": "2025-01-15T10:00:00Z",
  "products": [
    {
      "id": "prod-123",
      "name": "Product Name",
      "description": "Detailed description",
      "price": 99.99,
      "currency": "USD",
      "category": "Category Name",
      "url": "https://example.com/products/prod-123",
      "imageUrl": "https://example.com/images/prod-123.jpg",
      "availability": "in_stock",
      "rating": 4.5,
      "reviewCount": 234
    }
  ]
}
```

### Knowledge Graph Contribution

Consider submitting data to knowledge graphs:

- **Wikidata:** For notable companies/products
- **Google Knowledge Graph:** Via structured data
- **Schema.org:** Standard vocabulary

---

## Next.js Implementation for AI SEO

### Complete AI SEO Setup

#### 1. robots.ts with AI Crawlers

```typescript
// app/robots.ts
import type { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  const baseUrl = process.env.NEXT_PUBLIC_BASE_URL || 'https://example.com'

  return {
    rules: [
      // Default allow
      {
        userAgent: '*',
        allow: '/',
        disallow: ['/api/', '/admin/', '/private/'],
      },
      // OpenAI
      {
        userAgent: 'GPTBot',
        allow: '/',
        disallow: ['/api/', '/admin/'],
      },
      {
        userAgent: 'ChatGPT-User',
        allow: '/',
      },
      // Anthropic
      {
        userAgent: 'ClaudeBot',
        allow: '/',
      },
      {
        userAgent: 'Claude-Web',
        allow: '/',
      },
      {
        userAgent: 'Anthropic-AI',
        allow: '/',
      },
      // Perplexity
      {
        userAgent: 'PerplexityBot',
        allow: '/',
      },
      // Cohere
      {
        userAgent: 'cohere-ai',
        allow: '/',
      },
    ],
    sitemap: `${baseUrl}/sitemap.xml`,
  }
}
```

#### 2. llms.txt Route

```typescript
// app/llms.txt/route.ts
import { NextResponse } from 'next/server'

export async function GET() {
  const content = `# Your Company Name

> Brief description of your company and what you offer.

## Products

- [Product 1](/products/product-1): Description of product 1
- [Product 2](/products/product-2): Description of product 2

## Documentation

- [Getting Started](/docs/getting-started): How to get started
- [API Reference](/docs/api): Complete API documentation
- [Guides](/docs/guides): Step-by-step tutorials

## Company

- [About Us](/about): Our mission and team
- [Blog](/blog): Latest articles and updates
- [Contact](/contact): Get in touch

## Support

- [Help Center](/help): FAQs and troubleshooting
- [Status](https://status.example.com): System status
`

  return new NextResponse(content, {
    headers: {
      'Content-Type': 'text/plain; charset=utf-8',
      'Cache-Control': 'public, max-age=86400', // Cache for 24 hours
    },
  })
}
```

#### 3. Schema Component

```typescript
// components/JsonLd.tsx
interface JsonLdProps {
  data: Record<string, unknown>
}

export function JsonLd({ data }: JsonLdProps) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{
        __html: JSON.stringify(data, null, 0),
      }}
    />
  )
}

// Usage in layout or page
import { JsonLd } from '@/components/JsonLd'

export default function RootLayout({ children }) {
  const organizationSchema = {
    '@context': 'https://schema.org',
    '@type': 'Organization',
    name: 'Your Company',
    url: 'https://example.com',
    logo: 'https://example.com/logo.png',
    description: 'Your company description',
    sameAs: [
      'https://twitter.com/yourcompany',
      'https://linkedin.com/company/yourcompany',
    ],
  }

  return (
    <html lang="en">
      <body>
        <JsonLd data={organizationSchema} />
        {children}
      </body>
    </html>
  )
}
```

#### 4. FAQ Page with Schema

```typescript
// app/faq/page.tsx
import { JsonLd } from '@/components/JsonLd'
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Frequently Asked Questions | Your Company',
  description: 'Find answers to common questions about our product.',
}

const faqs = [
  {
    question: 'What is Your Product?',
    answer: 'Your Product is a comprehensive solution that helps businesses...',
  },
  {
    question: 'How much does it cost?',
    answer: 'Pricing starts at $29/month for individuals. Team plans start at $99/month...',
  },
  // More FAQs...
]

export default function FAQPage() {
  const faqSchema = {
    '@context': 'https://schema.org',
    '@type': 'FAQPage',
    mainEntity: faqs.map((faq) => ({
      '@type': 'Question',
      name: faq.question,
      acceptedAnswer: {
        '@type': 'Answer',
        text: faq.answer,
      },
    })),
  }

  return (
    <>
      <JsonLd data={faqSchema} />
      <main>
        <h1>Frequently Asked Questions</h1>
        {faqs.map((faq, index) => (
          <section key={index}>
            <h2>{faq.question}</h2>
            <p>{faq.answer}</p>
          </section>
        ))}
      </main>
    </>
  )
}
```

#### 5. Article Page with Full Schema

```typescript
// app/blog/[slug]/page.tsx
import { JsonLd } from '@/components/JsonLd'
import { getPost } from '@/lib/posts'
import type { Metadata } from 'next'

export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await getPost(params.slug)

  return {
    title: `${post.title} | Your Company Blog`,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      type: 'article',
      publishedTime: post.publishedAt,
      modifiedTime: post.updatedAt,
      authors: [post.author.name],
      images: [post.featuredImage],
    },
    alternates: {
      canonical: `https://example.com/blog/${params.slug}`,
    },
  }
}

export default async function BlogPost({ params }) {
  const post = await getPost(params.slug)

  const articleSchema = {
    '@context': 'https://schema.org',
    '@type': 'Article',
    headline: post.title,
    description: post.excerpt,
    image: post.featuredImage,
    datePublished: post.publishedAt,
    dateModified: post.updatedAt,
    author: {
      '@type': 'Person',
      name: post.author.name,
      url: `https://example.com/author/${post.author.slug}`,
      jobTitle: post.author.title,
    },
    publisher: {
      '@type': 'Organization',
      name: 'Your Company',
      logo: {
        '@type': 'ImageObject',
        url: 'https://example.com/logo.png',
      },
    },
    mainEntityOfPage: {
      '@type': 'WebPage',
      '@id': `https://example.com/blog/${params.slug}`,
    },
  }

  return (
    <>
      <JsonLd data={articleSchema} />
      <article>
        <header>
          <h1>{post.title}</h1>
          <time dateTime={post.publishedAt}>
            {new Date(post.publishedAt).toLocaleDateString()}
          </time>
          <address rel="author">By {post.author.name}</address>
        </header>
        <div dangerouslySetInnerHTML={{ __html: post.content }} />
      </article>
    </>
  )
}
```

---

## WordPress Implementation for AI SEO

### Essential Plugin Configuration

#### Rank Math AI SEO Settings

1. **Schema Settings:**
   - Enable all relevant schema types
   - Configure Organization schema in Global Settings
   - Set default Article schema for posts

2. **robots.txt Customization:**
   ```
   # Rank Math > General Settings > Edit robots.txt

   # Add AI crawlers
   User-agent: GPTBot
   Allow: /

   User-agent: ClaudeBot
   Allow: /

   User-agent: PerplexityBot
   Allow: /
   ```

#### Creating llms.txt in WordPress

**Method 1: Static File**
Upload `llms.txt` to your WordPress root directory via FTP/SFTP.

**Method 2: Dynamic Generation (functions.php)**

```php
// functions.php

// Create llms.txt endpoint
add_action('init', function() {
    add_rewrite_rule('^llms\.txt$', 'index.php?llms_txt=1', 'top');
});

add_filter('query_vars', function($vars) {
    $vars[] = 'llms_txt';
    return $vars;
});

add_action('template_redirect', function() {
    if (get_query_var('llms_txt')) {
        header('Content-Type: text/plain; charset=utf-8');
        header('Cache-Control: public, max-age=86400');

        echo "# " . get_bloginfo('name') . "\n\n";
        echo "> " . get_bloginfo('description') . "\n\n";

        // Pages
        echo "## Main Pages\n\n";
        $pages = get_pages(['number' => 10, 'sort_column' => 'menu_order']);
        foreach ($pages as $page) {
            echo "- [" . $page->post_title . "](" . get_permalink($page) . "): " .
                 wp_trim_words($page->post_excerpt ?: $page->post_content, 15) . "\n";
        }

        // Recent Posts
        echo "\n## Recent Articles\n\n";
        $posts = get_posts(['numberposts' => 10]);
        foreach ($posts as $post) {
            echo "- [" . $post->post_title . "](" . get_permalink($post) . "): " .
                 wp_trim_words($post->post_excerpt ?: $post->post_content, 15) . "\n";
        }

        // Categories
        echo "\n## Categories\n\n";
        $categories = get_categories(['number' => 10]);
        foreach ($categories as $cat) {
            echo "- [" . $cat->name . "](" . get_category_link($cat) . "): " .
                 $cat->description . "\n";
        }

        exit;
    }
});

// Flush rewrite rules on activation
register_activation_hook(__FILE__, function() {
    flush_rewrite_rules();
});
```

### Custom Schema in WordPress

**Using Rank Math Code:**
```php
// Add custom schema to specific pages
add_filter('rank_math/json_ld', function($data, $jsonld) {
    if (is_page('pricing')) {
        $data['SoftwareApplication'] = [
            '@type' => 'SoftwareApplication',
            'name' => 'Your Product',
            'applicationCategory' => 'BusinessApplication',
            'offers' => [
                '@type' => 'AggregateOffer',
                'lowPrice' => '29',
                'highPrice' => '299',
                'priceCurrency' => 'USD',
            ],
        ];
    }
    return $data;
}, 10, 2);
```

### WordPress AI SEO Checklist

- [ ] Rank Math or Yoast SEO configured
- [ ] Organization schema set up
- [ ] robots.txt includes AI crawlers
- [ ] llms.txt file created
- [ ] FAQ schema on relevant pages
- [ ] Article schema on blog posts
- [ ] Product schema on product pages
- [ ] Server-side caching enabled
- [ ] CDN configured
- [ ] No critical content behind JavaScript

---

## Monitoring AI Visibility

### Manual Testing Process

**Weekly Testing Routine:**

1. **Test key queries in each AI platform:**
   - ChatGPT
   - Perplexity
   - Claude
   - Google (for AI Overviews)
   - Bing Copilot

2. **Document:**
   - Was your content cited?
   - What was cited (exact text)?
   - Source attribution accuracy
   - Competitor citations

**Example Test Queries:**
- "What is [your product]?"
- "Best [your category] tools"
- "[Your product] vs [competitor]"
- "How to [task your product helps with]"
- "[Your brand] pricing"

### Log Analysis

Check server logs for AI crawler activity:

```bash
# Search for AI bot access
grep -E "GPTBot|ClaudeBot|PerplexityBot|ChatGPT-User" access.log

# Count AI bot requests
grep -E "GPTBot|ClaudeBot|PerplexityBot" access.log | wc -l

# See which pages AI bots access
grep "GPTBot" access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -20
```

### Analytics Configuration

**Track AI referral traffic:**

```javascript
// Google Analytics 4 - Custom dimension for AI traffic
// Check referrer for AI platforms

// In your analytics setup, create segments for:
// - chat.openai.com
// - perplexity.ai
// - claude.ai
// - bing.com (Copilot traffic)
```

### Emerging GEO Tools

| Tool | Capabilities |
|------|--------------|
| Ottimo | AI visibility tracking |
| BrightEdge | AI search monitoring (enterprise) |
| Semrush | Adding GEO features |
| Ahrefs | AI citation tracking |

---

## Technical AI SEO Checklist

### Implementation Checklist

**Crawler Access:**
- [ ] robots.txt allows GPTBot
- [ ] robots.txt allows ClaudeBot
- [ ] robots.txt allows PerplexityBot
- [ ] robots.txt allows other AI crawlers
- [ ] No critical content blocked

**llms.txt:**
- [ ] llms.txt file created
- [ ] Accurate site description
- [ ] Key pages listed with descriptions
- [ ] URLs are correct and working
- [ ] Updated when site changes

**Schema Markup:**
- [ ] Organization schema on all pages
- [ ] Article schema on blog posts
- [ ] FAQPage schema on FAQ content
- [ ] Product schema on product pages
- [ ] HowTo schema on tutorials
- [ ] Schema validates without errors

**HTML Structure:**
- [ ] Semantic HTML elements used
- [ ] Proper heading hierarchy
- [ ] Content in HTML (not just JavaScript)
- [ ] Tables for comparative data
- [ ] Lists for enumerated content

**Content Accessibility:**
- [ ] Server-side rendering for key content
- [ ] Images have descriptive alt text
- [ ] No content behind login (or alternative provided)
- [ ] No infinite scroll without pagination
- [ ] PDF content also in HTML format

**Technical Infrastructure:**
- [ ] Fast server response time
- [ ] CDN configured
- [ ] HTTPS enabled
- [ ] No JavaScript-only content for important pages
- [ ] Mobile-friendly rendering

### Monthly Audit Checklist

- [ ] Test AI platform citations
- [ ] Review server logs for AI crawler activity
- [ ] Update llms.txt if site changed
- [ ] Verify schema still validates
- [ ] Check for new AI crawlers to allow
- [ ] Review competitor AI visibility
- [ ] Update content for freshness signals
- [ ] Analyze AI referral traffic trends

---

## Quick Reference: AI Bot User Agents

```
# OpenAI
GPTBot
ChatGPT-User

# Anthropic
ClaudeBot
Claude-Web
Anthropic-AI

# Perplexity
PerplexityBot

# Google AI
Google-Extended

# Microsoft
Bingbot (includes Copilot)

# Others
cohere-ai
Applebot
facebookexternalhit
Bytespider
CCBot
Diffbot
```

---

*Last Updated: January 2026*
*AI SEO is rapidly evolving. Review and update this guide monthly as new platforms and standards emerge.*
