# Technical SEO: The Complete Implementation Guide for 2025-2026

> Comprehensive technical SEO requirements, checklists, and implementation guides for Next.js and WordPress websites.

---

## Table of Contents

1. [Technical SEO Fundamentals](#technical-seo-fundamentals)
2. [Core Web Vitals Optimization](#core-web-vitals-optimization)
3. [Crawling & Indexing](#crawling--indexing)
4. [Site Architecture](#site-architecture)
5. [URL Structure & Canonicalization](#url-structure--canonicalization)
6. [Schema Markup Implementation](#schema-markup-implementation)
7. [Mobile Optimization](#mobile-optimization)
8. [Security (HTTPS)](#security-https)
9. [Next.js Technical SEO](#nextjs-technical-seo)
10. [WordPress Technical SEO](#wordpress-technical-seo)
11. [Technical Audit Checklist](#technical-audit-checklist)
12. [Tools & Monitoring](#tools--monitoring)

---

## Technical SEO Fundamentals

### What is Technical SEO?

Technical SEO involves optimizing the infrastructure of your website to help search engines:

1. **Crawl** your site efficiently
2. **Index** your content correctly
3. **Render** your pages properly
4. **Understand** your content structure
5. **Serve** your pages to users quickly

### Why Technical SEO Matters

- **40% of users abandon** websites that take more than 3 seconds to load
- **Only 33% of websites** pass Core Web Vitals
- **Mobile devices account for 63%** of organic searches
- Technical issues can prevent all your content from ranking

### The Technical SEO Hierarchy

```
Level 1: Crawlability (Can Google find your pages?)
    ↓
Level 2: Indexability (Can Google add pages to its index?)
    ↓
Level 3: Renderability (Can Google see your content?)
    ↓
Level 4: Rankability (Can your pages compete for rankings?)
```

---

## Core Web Vitals Optimization

### 2025 Metrics & Thresholds

| Metric | What It Measures | Good | Needs Work | Poor |
|--------|------------------|------|------------|------|
| **LCP** | Loading performance | ≤2.5s | 2.5-4s | >4s |
| **INP** | Interactivity (replaced FID in 2024) | ≤200ms | 200-500ms | >500ms |
| **CLS** | Visual stability | ≤0.1 | 0.1-0.25 | >0.25 |

### Largest Contentful Paint (LCP) Optimization

**What triggers LCP:**
- `<img>` elements
- `<video>` poster images
- Elements with `background-image`
- Block-level elements with text

**Optimization Strategies:**

#### 1. Optimize Images

```html
<!-- Use modern formats -->
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description" width="800" height="600">
</picture>

<!-- Preload LCP image -->
<link rel="preload" as="image" href="hero-image.webp">
```

#### 2. Optimize Server Response Time (TTFB)

- Use a CDN
- Implement server-side caching
- Optimize database queries
- Use HTTP/2 or HTTP/3
- Consider edge computing

#### 3. Eliminate Render-Blocking Resources

```html
<!-- Defer non-critical CSS -->
<link rel="preload" href="styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">

<!-- Defer non-critical JS -->
<script src="script.js" defer></script>
```

#### 4. Inline Critical CSS

```html
<head>
  <style>
    /* Critical above-the-fold styles */
    .hero { background: #fff; }
    .nav { display: flex; }
  </style>
  <link rel="preload" href="full-styles.css" as="style">
</head>
```

### Interaction to Next Paint (INP) Optimization

**What affects INP:**
- Click, tap, and keyboard interactions
- JavaScript execution time
- Main thread blocking

**Optimization Strategies:**

#### 1. Minimize JavaScript

```javascript
// Bad: Large bundle blocking main thread
import { everything } from 'huge-library';

// Good: Import only what you need
import { specificFunction } from 'huge-library/specific';
```

#### 2. Break Up Long Tasks

```javascript
// Bad: Long-running task
function processLargeArray(items) {
  items.forEach(item => heavyComputation(item));
}

// Good: Yield to main thread
async function processLargeArray(items) {
  for (const item of items) {
    heavyComputation(item);
    // Yield to main thread periodically
    if (shouldYield()) {
      await scheduler.yield();
    }
  }
}
```

#### 3. Debounce/Throttle Event Handlers

```javascript
// Debounce scroll handlers
const handleScroll = debounce(() => {
  // Handle scroll
}, 100);

window.addEventListener('scroll', handleScroll, { passive: true });
```

### Cumulative Layout Shift (CLS) Optimization

**Common CLS Causes:**
- Images without dimensions
- Ads/embeds without reserved space
- Dynamically injected content
- Web fonts causing FOIT/FOUT

**Optimization Strategies:**

#### 1. Always Set Image Dimensions

```html
<!-- Always specify width and height -->
<img src="image.jpg" width="800" height="600" alt="Description">

<!-- Or use aspect-ratio CSS -->
<style>
  .image-container {
    aspect-ratio: 16 / 9;
  }
</style>
```

#### 2. Reserve Space for Ads/Embeds

```css
.ad-container {
  min-height: 250px;
  background-color: #f0f0f0;
}

.video-embed {
  aspect-ratio: 16 / 9;
}
```

#### 3. Optimize Font Loading

```css
/* Prevent layout shift from fonts */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap; /* or optional */
}
```

```html
<!-- Preload critical fonts -->
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>
```

#### 4. Avoid Inserting Content Above Existing Content

```javascript
// Bad: Insert at top
container.prepend(newElement);

// Good: Insert at bottom or use fixed positioning
container.append(newElement);
```

---

## Crawling & Indexing

### robots.txt Configuration

**Location:** `https://yourdomain.com/robots.txt`

**Basic Template:**
```
# Allow all crawlers
User-agent: *
Allow: /

# Disallow admin/private areas
Disallow: /admin/
Disallow: /private/
Disallow: /api/
Disallow: /checkout/
Disallow: /*?*sort=
Disallow: /*?*filter=

# Sitemap location
Sitemap: https://yourdomain.com/sitemap.xml
```

**Advanced Configuration:**
```
# Google
User-agent: Googlebot
Allow: /
Crawl-delay: 1

# Bing
User-agent: Bingbot
Allow: /
Crawl-delay: 2

# Block specific bots
User-agent: BadBot
Disallow: /

# AI Crawlers (allow for GEO)
User-agent: GPTBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /
```

**Common Mistakes to Avoid:**
- Accidentally blocking CSS/JS files
- Blocking entire site with `Disallow: /`
- Not including sitemap reference
- Using `Allow` without `User-agent`

### XML Sitemap

**Requirements:**
- Maximum 50,000 URLs per sitemap
- Maximum 50MB uncompressed size
- Use sitemap index for large sites
- Include only canonical URLs
- Update `lastmod` when content changes

**Basic Sitemap Structure:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2025-01-15</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://example.com/about</loc>
    <lastmod>2025-01-10</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

**Sitemap Index (for large sites):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>https://example.com/sitemap-pages.xml</loc>
    <lastmod>2025-01-15</lastmod>
  </sitemap>
  <sitemap>
    <loc>https://example.com/sitemap-posts.xml</loc>
    <lastmod>2025-01-15</lastmod>
  </sitemap>
</sitemapindex>
```

### Google Search Console Setup

**Verification Methods:**
1. HTML file upload
2. HTML meta tag
3. DNS TXT record (recommended for security)
4. Google Analytics
5. Google Tag Manager

**Essential Actions After Setup:**
1. Submit sitemap
2. Request indexing for important pages
3. Set up email alerts for issues
4. Review Core Web Vitals report
5. Check mobile usability

### Index Coverage Issues

**Common Issues & Fixes:**

| Issue | Cause | Fix |
|-------|-------|-----|
| Discovered - not indexed | Low quality/duplicate | Improve content, add canonical |
| Crawled - not indexed | Thin content | Expand or consolidate |
| Blocked by robots.txt | Robots.txt rule | Update robots.txt |
| Duplicate without canonical | Missing canonical | Add canonical tags |
| Soft 404 | Thin page returning 200 | Return proper 404 or add content |

---

## Site Architecture

### Optimal Structure

**The Flat Architecture Principle:**
Every page should be reachable within 3 clicks from the homepage.

```
Homepage (/)
├── Category A (/category-a/)
│   ├── Subcategory 1 (/category-a/subcategory-1/)
│   │   ├── Page 1
│   │   └── Page 2
│   └── Subcategory 2
├── Category B (/category-b/)
└── Category C (/category-c/)
```

### Internal Linking Strategy

**Best Practices:**
- Link from high-authority pages to important pages
- Use descriptive anchor text
- Maintain reasonable link counts (under 100-150 per page)
- Create hub pages for topic clusters
- Update old content with links to new content

**Link Equity Flow:**
```
Homepage (highest authority)
    ↓ passes equity to
Category Pages
    ↓ passes equity to
Subcategory Pages
    ↓ passes equity to
Individual Pages
```

### Breadcrumb Navigation

**HTML Implementation:**
```html
<nav aria-label="Breadcrumb">
  <ol itemscope itemtype="https://schema.org/BreadcrumbList">
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/">
        <span itemprop="name">Home</span>
      </a>
      <meta itemprop="position" content="1" />
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/category/">
        <span itemprop="name">Category</span>
      </a>
      <meta itemprop="position" content="2" />
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <span itemprop="name">Current Page</span>
      <meta itemprop="position" content="3" />
    </li>
  </ol>
</nav>
```

### Pagination

**Recommended Approach (2025):**
- Use `rel="next"` and `rel="prev"` (optional, Google may ignore)
- Implement view-all pages when feasible
- Ensure each page has unique content value
- Use self-referencing canonicals on paginated pages

```html
<!-- Page 2 of 10 -->
<link rel="canonical" href="https://example.com/blog/page/2/">
<link rel="prev" href="https://example.com/blog/">
<link rel="next" href="https://example.com/blog/page/3/">
```

---

## URL Structure & Canonicalization

### URL Best Practices

**Do:**
```
https://example.com/seo-best-practices/
https://example.com/products/blue-widget/
https://example.com/blog/how-to-optimize-seo/
```

**Don't:**
```
https://example.com/p?id=12345
https://example.com/SEO-Best-Practices
https://example.com/blog/2025/01/22/the-ultimate-seo-guide/
```

**Rules:**
- Use lowercase letters
- Use hyphens (not underscores)
- Keep URLs short (3-5 words)
- Include target keyword
- Avoid parameters when possible
- Avoid dates (for evergreen content)
- Use trailing slashes consistently

### Canonical Tags

**Purpose:** Tell search engines which URL is the "master" version

**Implementation:**
```html
<!-- Self-referencing canonical (every page) -->
<link rel="canonical" href="https://example.com/current-page/">

<!-- Cross-domain canonical -->
<link rel="canonical" href="https://other-domain.com/original-page/">
```

**When to Use:**
- Every page should have a canonical tag
- Duplicate content (www vs non-www, http vs https)
- URL parameters (filters, sorting, tracking)
- Syndicated content
- Similar/near-duplicate pages

### Redirect Strategy

**Redirect Types:**

| Type | When to Use | SEO Impact |
|------|-------------|------------|
| 301 | Permanent move | Passes ~90-99% link equity |
| 302 | Temporary move | Doesn't pass link equity |
| 307 | Temporary (HTTP/1.1) | Same as 302 |
| 308 | Permanent (HTTP/1.1) | Same as 301 |

**Best Practices:**
- Use 301 for permanent changes
- Avoid redirect chains (A→B→C)
- Update internal links to final destination
- Keep redirects for at least 1 year
- Audit redirects annually

### Handling Duplicate Content

**Common Duplicate Content Scenarios:**

1. **WWW vs Non-WWW**
   ```
   Redirect: www.example.com → example.com (or vice versa)
   ```

2. **HTTP vs HTTPS**
   ```
   Redirect: http://example.com → https://example.com
   ```

3. **Trailing Slash**
   ```
   Pick one and redirect: /page/ ↔ /page
   ```

4. **URL Parameters**
   ```html
   <link rel="canonical" href="https://example.com/products/">
   <!-- Even when accessed via /products/?sort=price -->
   ```

5. **Pagination**
   ```html
   <!-- Each paginated page canonicals to itself -->
   <!-- Page 2 -->
   <link rel="canonical" href="https://example.com/blog/page/2/">
   ```

---

## Schema Markup Implementation

### Priority Schema Types

#### 1. Organization Schema

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Your Company Name",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "sameAs": [
    "https://twitter.com/yourcompany",
    "https://linkedin.com/company/yourcompany",
    "https://facebook.com/yourcompany"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+1-555-555-5555",
    "contactType": "customer service"
  }
}
```

#### 2. WebSite Schema (with Sitelinks Search)

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Your Site Name",
  "url": "https://example.com",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "https://example.com/search?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
```

#### 3. Article Schema

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Article Title",
  "image": "https://example.com/image.jpg",
  "author": {
    "@type": "Person",
    "name": "Author Name",
    "url": "https://example.com/author/name"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Publisher Name",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "datePublished": "2025-01-15",
  "dateModified": "2025-01-20"
}
```

#### 4. FAQPage Schema

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is technical SEO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Technical SEO involves optimizing website infrastructure..."
      }
    },
    {
      "@type": "Question",
      "name": "How important is page speed?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Page speed is crucial for both user experience and rankings..."
      }
    }
  ]
}
```

#### 5. Product Schema

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Product Name",
  "image": "https://example.com/product.jpg",
  "description": "Product description",
  "brand": {
    "@type": "Brand",
    "name": "Brand Name"
  },
  "offers": {
    "@type": "Offer",
    "price": "99.99",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock",
    "url": "https://example.com/product"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "reviewCount": "100"
  }
}
```

#### 6. BreadcrumbList Schema

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://example.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Category",
      "item": "https://example.com/category"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Current Page"
    }
  ]
}
```

### Schema Implementation Methods

**Method 1: JSON-LD (Recommended)**
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  ...
}
</script>
```

**Method 2: Microdata**
```html
<article itemscope itemtype="https://schema.org/Article">
  <h1 itemprop="headline">Title</h1>
  <span itemprop="author">Author Name</span>
</article>
```

**Method 3: RDFa**
```html
<article vocab="https://schema.org/" typeof="Article">
  <h1 property="headline">Title</h1>
</article>
```

**Recommendation:** Use JSON-LD—it's easier to maintain and Google's preferred format.

### Schema Testing

- [Google Rich Results Test](https://search.google.com/test/rich-results)
- [Schema.org Validator](https://validator.schema.org/)
- Google Search Console → Enhancements reports

---

## Mobile Optimization

### Mobile-First Indexing

Google predominantly uses the mobile version of your site for indexing and ranking.

**Requirements:**
- Same content on mobile and desktop
- Same meta tags on mobile and desktop
- Same structured data on mobile and desktop
- Images properly sized and accessible
- Mobile-friendly design

### Responsive Design Checklist

```css
/* Base responsive setup */
html {
  font-size: 16px; /* Minimum readable size */
}

/* Viewport meta tag (required) */
<meta name="viewport" content="width=device-width, initial-scale=1">

/* Touch targets */
button, a {
  min-height: 48px;
  min-width: 48px;
  padding: 12px;
}

/* Readable text */
body {
  font-size: 16px;
  line-height: 1.5;
}

/* No horizontal scroll */
body {
  overflow-x: hidden;
}

/* Responsive images */
img {
  max-width: 100%;
  height: auto;
}
```

### Mobile Usability Issues

| Issue | Fix |
|-------|-----|
| Text too small | Minimum 16px font size |
| Clickable elements too close | 8px+ spacing between tap targets |
| Content wider than screen | Responsive CSS, viewport meta |
| Viewport not set | Add viewport meta tag |
| Intrusive interstitials | Remove or use compliant pop-ups |

### AMP (Accelerated Mobile Pages)

**2025 Status:** AMP is no longer required for top stories or core ranking benefits.

**When to consider AMP:**
- Publisher/news sites (some carousel benefits)
- Email AMP (interactive emails)

**When to skip AMP:**
- Most websites—focus on Core Web Vitals instead

---

## Security (HTTPS)

### HTTPS Requirements

**As of 2025:**
- 97% of top 1,000 sites use HTTPS
- Google displays security warnings for HTTP sites
- HTTPS is a confirmed ranking factor

### SSL/TLS Implementation Checklist

- [ ] Install SSL certificate (Let's Encrypt is free)
- [ ] Redirect all HTTP to HTTPS (301 redirect)
- [ ] Update internal links to HTTPS
- [ ] Update canonical tags to HTTPS
- [ ] Update sitemap to HTTPS URLs
- [ ] Update Google Search Console property
- [ ] Check for mixed content warnings
- [ ] Enable HSTS header

**HSTS Header:**
```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

### Security Headers

```
# Recommended security headers
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: [your policy]
```

---

## Next.js Technical SEO

### Why Next.js for SEO

Next.js provides built-in features that make SEO implementation easier:

- Server-Side Rendering (SSR) by default
- Static Site Generation (SSG) options
- Incremental Static Regeneration (ISR)
- Built-in Metadata API
- Automatic image optimization
- Built-in font optimization

### Metadata API (App Router)

**Static Metadata:**
```typescript
// app/page.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Page Title | Brand Name',
  description: 'Page description for search engines',
  keywords: ['keyword1', 'keyword2'],
  openGraph: {
    title: 'OG Title',
    description: 'OG Description',
    images: ['/og-image.jpg'],
    type: 'website',
  },
  twitter: {
    card: 'summary_large_image',
    title: 'Twitter Title',
    description: 'Twitter Description',
    images: ['/twitter-image.jpg'],
  },
  robots: {
    index: true,
    follow: true,
  },
  alternates: {
    canonical: 'https://example.com/page',
  },
}
```

**Dynamic Metadata:**
```typescript
// app/blog/[slug]/page.tsx
import type { Metadata } from 'next'

type Props = {
  params: { slug: string }
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const post = await getPost(params.slug)

  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [post.featuredImage],
    },
  }
}
```

### robots.txt in Next.js

**Method 1: Static file (app/robots.txt)**
```
User-agent: *
Allow: /
Disallow: /api/
Disallow: /admin/

Sitemap: https://example.com/sitemap.xml
```

**Method 2: Dynamic generation (app/robots.ts)**
```typescript
import type { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: '*',
        allow: '/',
        disallow: ['/api/', '/admin/'],
      },
      {
        userAgent: 'GPTBot',
        allow: '/',
      },
    ],
    sitemap: 'https://example.com/sitemap.xml',
  }
}
```

### sitemap.xml in Next.js

**Static Sitemap (app/sitemap.ts):**
```typescript
import type { MetadataRoute } from 'next'

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: 'https://example.com',
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 1,
    },
    {
      url: 'https://example.com/about',
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.8,
    },
  ]
}
```

**Dynamic Sitemap with Database:**
```typescript
import type { MetadataRoute } from 'next'
import { getAllPosts } from '@/lib/posts'

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getAllPosts()

  const postUrls = posts.map((post) => ({
    url: `https://example.com/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
    changeFrequency: 'weekly' as const,
    priority: 0.7,
  }))

  return [
    {
      url: 'https://example.com',
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 1,
    },
    ...postUrls,
  ]
}
```

### Image Optimization (next/image)

```typescript
import Image from 'next/image'

// Optimized image with SEO attributes
<Image
  src="/hero.jpg"
  alt="Descriptive alt text for SEO"
  width={1200}
  height={630}
  priority // For LCP image
  placeholder="blur"
  blurDataURL="data:image/jpeg;base64,..."
/>
```

**Benefits:**
- Automatic WebP/AVIF conversion
- Automatic lazy loading (except priority images)
- Prevents CLS with required dimensions
- Responsive images with srcset

### Font Optimization (next/font)

```typescript
import { Inter } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap', // Prevents FOIT
})

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  )
}
```

### Schema Markup in Next.js

```typescript
// components/JsonLd.tsx
export function JsonLd({ data }: { data: object }) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }}
    />
  )
}

// Usage in page
import { JsonLd } from '@/components/JsonLd'

export default function ArticlePage() {
  const articleSchema = {
    '@context': 'https://schema.org',
    '@type': 'Article',
    headline: 'Article Title',
    // ... rest of schema
  }

  return (
    <>
      <JsonLd data={articleSchema} />
      <article>...</article>
    </>
  )
}
```

### Rendering Strategies

**Choose the right strategy for each page:**

| Strategy | Use Case | SEO Impact |
|----------|----------|------------|
| **SSG** | Static content (blog, docs) | Best - pre-rendered HTML |
| **ISR** | Content that updates periodically | Excellent - fresh + fast |
| **SSR** | Highly dynamic, personalized | Good - always fresh |
| **CSR** | Interactive dashboards | Poor - requires JS |

**ISR Example:**
```typescript
// Revalidate every 60 seconds
export const revalidate = 60

export default async function Page() {
  const data = await fetchData()
  return <div>{data}</div>
}
```

### Next.js SEO Checklist

- [ ] Using App Router with Metadata API
- [ ] Dynamic sitemap.xml generation
- [ ] Proper robots.txt configuration
- [ ] Using next/image for all images
- [ ] Using next/font for font optimization
- [ ] Using next/script for third-party scripts
- [ ] Implemented JSON-LD schema
- [ ] SSG/ISR for static content
- [ ] Canonical URLs set correctly
- [ ] Open Graph and Twitter cards configured
- [ ] 404 and error pages customized
- [ ] Trailing slash consistency

---

## WordPress Technical SEO

### Essential Plugins

**SEO Plugins (Choose One):**

| Plugin | Best For | Key Features |
|--------|----------|--------------|
| **Rank Math** | Feature-rich free option | 20+ schema types, redirects, multi-keyword |
| **Yoast SEO** | Beginners, stability | Simple interface, great documentation |
| **All in One SEO** | Balance of both | Good features, easy to use |

**Performance Plugins:**
- WP Rocket (paid) or LiteSpeed Cache (free)
- Imagify or ShortPixel (image optimization)
- Perfmatters (disable bloat)

**Other Essential Plugins:**
- Redirection (redirect management)
- Broken Link Checker
- WP Super Cache or W3 Total Cache

### WordPress Settings Checklist

**Settings → Reading:**
- [ ] "Discourage search engines" is UNCHECKED

**Settings → Permalinks:**
- [ ] Use "Post name" structure (`/%postname%/`)
- [ ] NOT using date-based URLs

**Settings → Discussion:**
- [ ] Configure comment spam protection
- [ ] Disable pingbacks if not needed

### Rank Math Configuration

**1. General Settings:**
- Separator character: ` | ` or ` - `
- Site-wide meta settings
- Webmaster tools verification

**2. Titles & Meta:**
```
Homepage: %sitename% | %tagline%
Posts: %title% | %sitename%
Pages: %title% | %sitename%
Categories: %term% Archives | %sitename%
```

**3. Sitemap Settings:**
- Include: Posts, Pages, Products
- Exclude: Tags (usually), author archives
- Set proper priorities

**4. Schema Settings:**
- Organization or Person schema
- Default article type
- Enable rich snippets

### WordPress robots.txt

**Default WordPress robots.txt is minimal. Customize via plugin or theme:**

```
User-agent: *
Allow: /
Disallow: /wp-admin/
Allow: /wp-admin/admin-ajax.php
Disallow: /wp-includes/
Disallow: /trackback/
Disallow: /feed/
Disallow: /comments/

# AI Crawlers
User-agent: GPTBot
Allow: /

User-agent: ClaudeBot
Allow: /

Sitemap: https://example.com/sitemap_index.xml
```

### WordPress XML Sitemap

**Rank Math Sitemap Features:**
- Automatic generation
- Separate sitemaps per post type
- Sitemap index file
- Automatic submission to Google

**Configuration:**
- Exclude noindex pages
- Set proper priorities
- Include images in sitemap
- Add video sitemap if applicable

### WordPress Performance Optimization

**1. Hosting:**
- Use managed WordPress hosting (WP Engine, Kinsta, Cloudways)
- Enable PHP 8.x
- Use MySQL 8 or MariaDB 10.5+

**2. Caching:**
```php
// wp-config.php
define('WP_CACHE', true);
```

**3. Image Optimization:**
- Convert to WebP
- Lazy load below-fold images
- Specify dimensions
- Use CDN for media

**4. Database Optimization:**
- Remove post revisions (limit to 3-5)
- Clean spam comments
- Remove transients periodically

```php
// wp-config.php - Limit revisions
define('WP_POST_REVISIONS', 3);
```

**5. Disable Unused Features:**
```php
// functions.php
// Disable emojis
remove_action('wp_head', 'print_emoji_detection_script', 7);
remove_action('wp_print_styles', 'print_emoji_styles');

// Disable embeds
wp_deregister_script('wp-embed');

// Disable XML-RPC
add_filter('xmlrpc_enabled', '__return_false');
```

### WordPress Security

- [ ] Keep WordPress core updated
- [ ] Keep plugins/themes updated
- [ ] Use strong admin passwords
- [ ] Limit login attempts
- [ ] Enable two-factor authentication
- [ ] Use security plugin (Wordfence, Sucuri)
- [ ] Regular backups
- [ ] SSL certificate installed

### WordPress SEO Checklist

- [ ] SEO plugin installed and configured
- [ ] XML sitemap generated and submitted
- [ ] robots.txt customized
- [ ] Permalink structure set to Post name
- [ ] SSL/HTTPS enabled
- [ ] Caching plugin active
- [ ] Images optimized
- [ ] Lazy loading enabled
- [ ] Schema markup configured
- [ ] 404 page customized
- [ ] Search console verified
- [ ] Core Web Vitals passing

---

## Technical Audit Checklist

### Monthly Technical SEO Audit

**Crawling & Indexing:**
- [ ] Check Search Console for crawl errors
- [ ] Review index coverage report
- [ ] Verify robots.txt is correct
- [ ] Check sitemap is up-to-date
- [ ] Audit redirect chains

**Performance:**
- [ ] Test Core Web Vitals (PageSpeed Insights)
- [ ] Check mobile usability
- [ ] Review server response times
- [ ] Audit third-party scripts

**On-Page:**
- [ ] Check for missing meta descriptions
- [ ] Audit title tag lengths
- [ ] Verify canonical tags
- [ ] Check for duplicate content
- [ ] Validate schema markup

**Security:**
- [ ] Verify HTTPS on all pages
- [ ] Check for mixed content
- [ ] Review security headers
- [ ] Test SSL certificate expiry

### Quarterly Technical SEO Audit

**All monthly items, plus:**

- [ ] Full site crawl (Screaming Frog, Sitebulb)
- [ ] Internal link audit
- [ ] Broken link check
- [ ] Orphan page identification
- [ ] URL structure review
- [ ] Mobile usability deep dive
- [ ] International SEO audit (if applicable)
- [ ] Backlink profile toxicity check
- [ ] Competitor technical analysis

---

## Tools & Monitoring

### Free Tools

| Tool | Purpose |
|------|---------|
| Google Search Console | Index coverage, performance |
| Google PageSpeed Insights | Core Web Vitals |
| Google Mobile-Friendly Test | Mobile usability |
| Google Rich Results Test | Schema validation |
| Bing Webmaster Tools | Bing-specific insights |
| Screaming Frog (free up to 500 URLs) | Site crawling |

### Paid Tools

| Tool | Best For |
|------|----------|
| Ahrefs | Backlink analysis, site audits |
| SEMrush | Competitive analysis, audits |
| Screaming Frog (paid) | Large site crawling |
| Sitebulb | Visual audits |
| ContentKing | Real-time monitoring |

### Monitoring Setup

**Set up alerts for:**
- Significant traffic drops (>20%)
- Indexing issues
- Core Web Vitals regressions
- Security issues
- Server downtime

**Weekly checks:**
- Search Console impressions/clicks
- Index coverage changes
- New crawl errors

**Monthly checks:**
- Core Web Vitals report
- Full technical audit
- Competitor monitoring

---

## Quick Reference

### HTTP Status Codes for SEO

| Code | Meaning | SEO Impact |
|------|---------|------------|
| 200 | OK | Normal |
| 301 | Permanent redirect | Passes link equity |
| 302 | Temporary redirect | No equity passed |
| 304 | Not modified | Good for caching |
| 404 | Not found | Remove from index |
| 410 | Gone | Faster removal from index |
| 500 | Server error | Bad - fix immediately |
| 503 | Service unavailable | Temporary - use sparingly |

### Meta Robots Values

```html
<!-- Common combinations -->
<meta name="robots" content="index, follow"> <!-- Default -->
<meta name="robots" content="noindex, follow"> <!-- Don't index, follow links -->
<meta name="robots" content="index, nofollow"> <!-- Index, don't follow links -->
<meta name="robots" content="noindex, nofollow"> <!-- Don't index or follow -->
<meta name="robots" content="noarchive"> <!-- Don't cache -->
<meta name="robots" content="nosnippet"> <!-- No snippet in results -->
```

### Page Speed Targets

| Metric | Target |
|--------|--------|
| Time to First Byte | <200ms |
| First Contentful Paint | <1.8s |
| Largest Contentful Paint | <2.5s |
| Interaction to Next Paint | <200ms |
| Cumulative Layout Shift | <0.1 |
| Total Blocking Time | <300ms |

---

*Last Updated: January 2026*
*Review and update this guide quarterly as search engine requirements evolve.*
