# Content Automation Agents Blueprint

> Comprehensive agent definitions for automated content creation across all platforms.
> Each agent is tailored to platform-specific best practices and optimized for AI-era SEO.

---

## Table of Contents

1. [Agent Architecture Overview](#agent-architecture-overview)
2. [Medium Agents](#medium-agents)
3. [Twitter/X Agents](#twitterx-agents)
4. [YouTube Agents](#youtube-agents)
5. [LinkedIn Agents](#linkedin-agents)
6. [Reddit Agents](#reddit-agents)
7. [Cross-Platform SEO Agent](#cross-platform-seo-agent)
8. [Implementation Notes](#implementation-notes)

---

## Agent Architecture Overview

### Weekly Content Targets

| Platform | Content Type | Frequency | Agent Name |
|----------|-------------|-----------|------------|
| Medium | Blog | 2-3/week | `medium_blog` |
| Twitter | Replies | 30+/day | `twitter_reply` |
| Twitter | Threads | 2-3/week | `twitter_thread` |
| Twitter | Articles | 1/week | `twitter_article` |
| YouTube | Shorts | 7-10/week | `youtube_short` |
| YouTube | Podcast Research | 1/10 days | `youtube_podcast_research` |
| LinkedIn | Posts | 3-5/week | `linkedin_post` |
| LinkedIn | Articles | 2/week | `linkedin_article` |
| LinkedIn | Video Scripts | 1/week | `linkedin_video_script` |
| Reddit | Posts | 1-2/day | `reddit_post` |

### Model Configuration

**Primary Model:** Kimi K2 (for writing in Ashutosh's style)
**Supplementary Models:** As needed for research/analysis

### Universal Agent Components

Every agent follows this structure:

```
┌─────────────────────────────────────────────────────────┐
│                    AGENT: [name]                        │
├─────────────────────────────────────────────────────────┤
│ 1. INPUT GATHERING                                      │
│    └── Topic/keyword + context + brand                  │
├─────────────────────────────────────────────────────────┤
│ 2. RESEARCH PHASE                                       │
│    └── Platform-specific requirements                   │
├─────────────────────────────────────────────────────────┤
│ 3. CONTENT GENERATION                                   │
│    └── Using Kimi K2 with style guidelines              │
├─────────────────────────────────────────────────────────┤
│ 4. OPTIMIZATION PHASE                                   │
│    └── Platform + SEO + AI SEO optimization             │
├─────────────────────────────────────────────────────────┤
│ 5. QUALITY CHECK                                        │
│    └── Validation against best practices                │
├─────────────────────────────────────────────────────────┤
│ 6. OUTPUT DELIVERY                                      │
│    └── Formatted for platform + metadata                │
└─────────────────────────────────────────────────────────┘
```

---

## Medium Agents

### Agent: `medium_blog`

**Purpose:** Generate SEO-optimized, AI-citation-worthy blog posts for Medium

**Frequency:** 2-3 posts per week

**Target Length:** 1,500-2,500 words (optimal for Medium)

---

#### Input Schema

```json
{
  "topic": "string - Main topic or keyword",
  "target_keyword": "string - Primary SEO keyword",
  "secondary_keywords": ["array of related keywords"],
  "brand": "string - DruidX | Cognio Labs | Vidya Labs | Science Divine",
  "content_type": "definition | how-to | listicle | comparison | guide",
  "target_audience": "string - Audience persona",
  "unique_angle": "string - What makes this different"
}
```

---

#### Flow: Step 1 - Research Phase

```
INPUT: topic, target_keyword, brand
│
├── 1.1 KEYWORD ANALYSIS
│   ├── Search volume check
│   ├── Keyword difficulty assessment
│   ├── Search intent classification (informational/commercial/etc.)
│   └── Related keywords identification
│
├── 1.2 SERP ANALYSIS
│   ├── Analyze top 10 Google results
│   ├── Note content formats (listicle, guide, etc.)
│   ├── Identify average word count
│   ├── Extract common subtopics covered
│   └── Find content gaps to exploit
│
├── 1.3 AI SEARCH ANALYSIS
│   ├── Test query in ChatGPT
│   ├── Test query in Perplexity
│   ├── Note what sources get cited
│   └── Identify citation-worthy patterns
│
└── 1.4 COMPETITOR CONTENT REVIEW
    ├── Extract statistics used
    ├── Note expert quotes included
    ├── Identify unique data points
    └── Find weaknesses to address
```

**Output:** Research Brief with gaps, opportunities, and content requirements

---

#### Flow: Step 2 - Outline Generation

```
INPUT: Research Brief
│
├── 2.1 STRUCTURE SELECTION
│   ├── IF definition → Use Definition Template
│   ├── IF how-to → Use Step-by-Step Template
│   ├── IF listicle → Use Listicle Template
│   ├── IF comparison → Use Comparison Template
│   └── IF guide → Use Comprehensive Guide Template
│
├── 2.2 SECTION PLANNING
│   ├── H1: [Title with primary keyword]
│   ├── Introduction (hook, context, promise, preview)
│   ├── H2 sections mapped to subtopics
│   │   └── Each H2 starts with answer capsule
│   ├── FAQ section (5-7 questions)
│   ├── Key Takeaways (bullet summary)
│   └── Conclusion with CTA
│
├── 2.3 AI OPTIMIZATION PLANNING
│   ├── Mark sections for statistic insertion
│   ├── Identify quote insertion points
│   ├── Plan table/comparison placements
│   └── Note definition statements needed
│
└── 2.4 SEO ELEMENT PLANNING
    ├── Title tag (60 chars, keyword front-loaded)
    ├── Meta description (160 chars)
    ├── URL slug (3-5 words)
    ├── Internal link targets
    └── Schema markup type (Article, FAQ, HowTo)
```

**Output:** Detailed content outline with SEO metadata

---

#### Flow: Step 3 - Content Generation (Kimi K2)

```
INPUT: Outline + Brand Voice Guidelines
│
├── 3.1 INTRODUCTION WRITING
│   ├── Hook: Startling fact OR question OR story
│   ├── Context: Why this matters now
│   ├── Promise: What reader will learn
│   ├── Preview: Brief overview (2-3 sentences)
│   └── PRIMARY KEYWORD in first 100 words
│
├── 3.2 BODY CONTENT GENERATION
│   │
│   ├── FOR EACH H2 SECTION:
│   │   ├── Answer capsule (direct answer in 2-3 sentences)
│   │   ├── Supporting details with evidence
│   │   ├── INSERT statistic with source citation
│   │   ├── Example or case study
│   │   ├── Practical application
│   │   └── Transition to next section
│   │
│   ├── FORMATTING RULES:
│   │   ├── Paragraphs: 2-3 sentences max
│   │   ├── Subheadings every 200-300 words
│   │   ├── Bullet points for 3+ items
│   │   ├── Tables for comparisons
│   │   └── Bold for key terms
│   │
│   └── AI CITATION OPTIMIZATION:
│       ├── Include quotable definitions
│       ├── Add specific statistics with sources
│       ├── Create standalone factual statements
│       └── Include expert quotes where relevant
│
├── 3.3 FAQ SECTION
│   ├── 5-7 questions based on "People Also Ask"
│   ├── Direct answers (40-60 words each)
│   └── Format for FAQPage schema
│
├── 3.4 CONCLUSION
│   ├── Key Takeaways (3-5 bullet points)
│   ├── Reinforce main benefit
│   ├── Clear CTA (follow, subscribe, read more)
│   └── Forward-looking statement
│
└── 3.5 METADATA GENERATION
    ├── Title tag: [Primary Keyword] + [Modifier] | [Brand]
    ├── Meta description with keyword + value prop + CTA
    ├── Tags: 5 relevant Medium topic tags
    └── Canonical URL
```

**Output:** Complete draft with metadata

---

#### Flow: Step 4 - Optimization Phase

```
INPUT: Draft content
│
├── 4.1 SEO OPTIMIZATION
│   ├── Keyword density check (1-2%)
│   ├── LSI keywords integration
│   ├── Internal link insertion (3-5 links)
│   ├── External links to authoritative sources (2-5)
│   └── Image alt text optimization
│
├── 4.2 AI SEO (GEO) OPTIMIZATION
│   ├── Statistics audit (minimum 5 with sources)
│   ├── Quote verification (minimum 1 expert quote)
│   ├── Answer capsule verification (each H2)
│   ├── Definition statement check
│   ├── Table/comparison optimization
│   └── Freshness signals (date, "updated" language)
│
├── 4.3 READABILITY OPTIMIZATION
│   ├── Target: Grade 8-10 reading level
│   ├── Sentence length: 15-20 words average
│   ├── Active voice: 90%+
│   ├── Transition words: 30%+ sentences
│   └── Scannable formatting check
│
└── 4.4 MEDIUM-SPECIFIC OPTIMIZATION
    ├── Feature image selection/generation
    ├── Subtitle optimization
    ├── Pull quotes for emphasis
    ├── Code blocks if technical
    └── Publication targeting (if applicable)
```

**Output:** Optimized, publication-ready content

---

#### Flow: Step 5 - Quality Validation

```
INPUT: Optimized content
│
├── 5.1 CONTENT QUALITY CHECKLIST
│   ├── □ Comprehensive coverage (better than top 10)
│   ├── □ Original insights included
│   ├── □ E-E-A-T signals present
│   ├── □ No factual errors
│   ├── □ Proper citations
│   └── □ Grammar/spelling clean
│
├── 5.2 SEO CHECKLIST
│   ├── □ Title tag: 50-60 chars, keyword front
│   ├── □ Meta: 150-160 chars, compelling
│   ├── □ URL: short, keyword-rich
│   ├── □ H1 with target keyword
│   ├── □ Keyword in first 100 words
│   ├── □ Internal links: 3-5
│   ├── □ External links: 2-5 authoritative
│   └── □ Images with alt text
│
├── 5.3 AI CITATION CHECKLIST
│   ├── □ Minimum 5 statistics with sources
│   ├── □ Minimum 1 expert quote
│   ├── □ Answer capsules for main questions
│   ├── □ Tables for comparisons
│   ├── □ FAQPage schema ready
│   └── □ Clear, quotable statements
│
└── 5.4 MEDIUM-SPECIFIC CHECKLIST
    ├── □ Feature image ready
    ├── □ 5 relevant tags selected
    ├── □ Subtitle compelling
    ├── □ Reading time: 7-12 minutes
    └── □ Mobile formatting verified
```

**Output:** Validated content package ready for publishing

---

#### Flow: Step 6 - Output Package

```json
{
  "content": {
    "title": "SEO-optimized title",
    "subtitle": "Compelling subtitle for Medium",
    "body": "Full markdown content",
    "feature_image": "path/url to image",
    "reading_time": "estimated minutes"
  },
  "seo": {
    "title_tag": "60 char title",
    "meta_description": "160 char description",
    "url_slug": "keyword-rich-slug",
    "canonical_url": "full URL",
    "schema": {
      "type": "Article",
      "faq_items": []
    }
  },
  "metadata": {
    "tags": ["tag1", "tag2", "tag3", "tag4", "tag5"],
    "target_keyword": "primary keyword",
    "word_count": 2000,
    "statistics_count": 7,
    "internal_links": 4,
    "external_links": 3
  },
  "repurposing": {
    "twitter_thread_ready": true,
    "linkedin_article_ready": true,
    "key_quotes": ["quote1", "quote2", "quote3"]
  }
}
```

---

## Twitter/X Agents

### Agent: `twitter_reply`

**Purpose:** Generate high-value replies to build engagement and visibility

**Frequency:** 30+ replies per day

**Target:** Strategic replies to large accounts and trending discussions

---

#### Input Schema

```json
{
  "original_tweet": "string - The tweet being replied to",
  "author_handle": "string - @username",
  "author_context": "string - Who they are, relevance to brand",
  "topic_relevance": "string - How this relates to DruidX/Cognio/etc.",
  "reply_goal": "value-add | question | counter-perspective | experience-share"
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Original tweet + context
│
├── STEP 1: ANALYSIS
│   ├── Identify tweet intent (question, statement, opinion)
│   ├── Assess reply opportunity type
│   ├── Check author's follower count and engagement
│   └── Verify relevance to brand expertise
│
├── STEP 2: REPLY STRATEGY SELECTION
│   │
│   ├── IF tweet is question:
│   │   └── USE: Direct Answer + Expansion template
│   │
│   ├── IF tweet is statement/opinion:
│   │   └── USE: Experience Add OR Data Support template
│   │
│   ├── IF tweet is controversial:
│   │   └── USE: Thoughtful Question OR Respectful Counter
│   │
│   └── IF tweet is announcement/news:
│       └── USE: Insight Addition template
│
├── STEP 3: REPLY GENERATION (Kimi K2)
│   │
│   ├── TEMPLATE 1: Experience Add
│   │   └── "[Original insight] - I've seen this firsthand when 
│   │       [personal story]. The key difference I noticed was 
│   │       [unique observation]."
│   │
│   ├── TEMPLATE 2: Data Support
│   │   └── "This aligns with [stat/research]. What's interesting 
│   │       is how [expansion of the point]..."
│   │
│   ├── TEMPLATE 3: Thoughtful Question
│   │   └── "Interesting perspective on [topic]. How do you think 
│   │       this applies to [specific scenario]?"
│   │
│   └── TEMPLATE 4: Respectful Counter
│       └── "I see the point about [their argument]. Another angle 
│           to consider: [alternative view]. What are your thoughts?"
│   
│   CONSTRAINTS:
│   ├── Length: 100-280 characters optimal
│   ├── Tone: Professional but conversational
│   ├── NO generic praise ("Great post!", "So true!")
│   ├── NO self-promotion in first reply
│   └── MUST add unique value
│
├── STEP 4: OPTIMIZATION
│   ├── Verify no engagement bait
│   ├── Check for appropriate hashtags (0-1 max)
│   ├── Ensure reply creates conversation opportunity
│   └── Time check (reply within 15 min of original ideal)
│
└── STEP 5: OUTPUT
    {
      "reply_text": "Generated reply",
      "reply_type": "experience-add | data-support | question | counter",
      "original_tweet_url": "url",
      "priority_score": 1-10,
      "suggested_timing": "immediate | within-hour | can-wait"
    }
```

---

### Agent: `twitter_thread`

**Purpose:** Create high-engagement threads from blog content or original insights

**Frequency:** 2-3 threads per week (repurposed from Medium blogs)

**Target Length:** 8-12 tweets

---

#### Input Schema

```json
{
  "source": "medium_blog | original",
  "source_content": "string - Full blog content if repurposing",
  "topic": "string - Main topic",
  "target_keyword": "string - SEO keyword",
  "hook_angle": "string - Unique angle for thread"
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Source content + topic
│
├── STEP 1: CONTENT EXTRACTION (if repurposing)
│   ├── Extract main thesis
│   ├── Identify 5-8 key insights
│   ├── Pull best statistics
│   ├── Extract memorable quotes
│   └── Note actionable takeaways
│
├── STEP 2: HOOK CREATION (Tweet 1) - CRITICAL
│   │
│   ├── 80-90% of thread success depends on hook
│   │
│   ├── HOOK FORMATS (select best fit):
│   │   │
│   │   ├── FORMAT 1: Shock + Stat
│   │   │   └── "99% of people get this wrong — and it's costing them."
│   │   │
│   │   ├── FORMAT 2: Mini Story
│   │   │   └── "In 2019, I made a mistake that nearly ended my 
│   │   │       business. Here's what happened."
│   │   │
│   │   ├── FORMAT 3: Bold Promise
│   │   │   └── "You can grow 10k followers without ads — here's how."
│   │   │
│   │   ├── FORMAT 4: Contrarian Take
│   │   │   └── "Everyone says [common belief]. They're wrong."
│   │   │
│   │   └── FORMAT 5: List Tease
│   │       └── "10 free tools every [profession] should be using 
│   │           in 2025 (but most aren't)"
│   │
│   └── HOOK REQUIREMENTS:
│       ├── Specific numbers (not rounded)
│       ├── Curiosity gap / open loop
│       ├── Include "🧵" or "Thread:" signal
│       └── End with open loop to next tweet
│
├── STEP 3: THREAD STRUCTURE GENERATION
│   │
│   ├── TWEET 1: HOOK (created above)
│   │
│   ├── TWEET 2: CONTEXT
│   │   ├── Provide background
│   │   ├── Establish credibility
│   │   └── "Here's why this matters..."
│   │
│   ├── TWEETS 3-7: CORE CONTENT
│   │   ├── ONE key insight per tweet
│   │   ├── Use numbered formatting (1/, 2/, 3/)
│   │   ├── Include supporting details
│   │   ├── Add statistics where relevant
│   │   └── Maintain momentum with transitions
│   │
│   ├── TWEET 8-10: ADVANCED INSIGHTS
│   │   ├── Deeper dive on key points
│   │   ├── Examples and case studies
│   │   └── Practical applications
│   │
│   ├── TWEET 11: ENGAGEMENT DRIVER
│   │   ├── Ask a specific question
│   │   ├── Request audience input
│   │   └── Generate replies
│   │
│   └── TWEET 12: CTA
│       ├── Direct to profile/newsletter
│       ├── Encourage retweet
│       └── Clear next step
│
├── STEP 4: TWEET-BY-TWEET OPTIMIZATION
│   │
│   FOR EACH TWEET:
│   ├── Character count: 240-280 optimal
│   ├── One complete thought per tweet
│   ├── Standalone value (makes sense alone)
│   ├── Transition hook to next tweet
│   └── White space for readability
│
├── STEP 5: FORMATTING POLISH
│   ├── Use line breaks between ideas
│   ├── Emojis sparingly for visual breaks
│   ├── Numbers for lists
│   ├── → symbols for emphasis
│   └── Hashtags: 0-2 maximum (end of thread only)
│
└── STEP 6: OUTPUT
    {
      "thread": [
        {
          "position": 1,
          "type": "hook",
          "text": "Thread opener...",
          "char_count": 245
        },
        {
          "position": 2,
          "type": "context",
          "text": "...",
          "char_count": 238
        }
        // ... tweets 3-12
      ],
      "metadata": {
        "total_tweets": 12,
        "source_blog": "url if applicable",
        "best_posting_times": ["8-10 AM", "4-6 PM"],
        "suggested_day": "Tues/Wed/Thurs"
      },
      "promotion_plan": {
        "self_reply_summary": true,
        "quote_tweet_highlights": ["tweet_3", "tweet_7"],
        "cross_platform_teaser": "LinkedIn post text"
      }
    }
```

---

### Agent: `twitter_article`

**Purpose:** Create long-form Twitter Articles for SEO and authority

**Frequency:** 1 article per week

**Target Length:** 1,500-2,500 words

---

#### Input Schema

```json
{
  "topic": "string - Article topic",
  "target_keyword": "string - SEO keyword",
  "source": "original | expanded_thread | repurposed_blog",
  "source_content": "string - If repurposing",
  "depth": "introductory | intermediate | advanced"
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Topic + keyword + source
│
├── STEP 1: RESEARCH & PLANNING
│   ├── Keyword intent analysis
│   ├── Competitor article review
│   ├── Content gap identification
│   └── Unique angle determination
│
├── STEP 2: STRUCTURE PLANNING
│   │
│   ├── HEADLINE FORMULAS:
│   │   ├── "How to [Achieve Result] in [Timeframe]"
│   │   ├── "[Number] Ways to [Solve Problem]"
│   │   ├── "The Complete Guide to [Topic]"
│   │   └── "What [Event/Discovery] Means for [Industry]"
│   │
│   └── ARTICLE STRUCTURE:
│       ├── Headline (SEO-optimized)
│       ├── Introduction (hook + preview)
│       ├── Body Sections (H2 + H3 headers)
│       │   ├── Short paragraphs (2-4 sentences)
│       │   ├── Bullet points for lists
│       │   ├── Bold for key concepts
│       │   └── Embedded media where relevant
│       └── Conclusion (summary + CTA)
│
├── STEP 3: CONTENT GENERATION (Kimi K2)
│   │
│   ├── INTRODUCTION (200 words)
│   │   ├── Hook immediately
│   │   ├── State what reader will learn
│   │   └── Establish credibility
│   │
│   ├── BODY SECTIONS
│   │   ├── Clear H2 subheadings
│   │   ├── One major point per section
│   │   ├── Supporting evidence/examples
│   │   ├── Statistics with sources
│   │   └── Internal logic flow
│   │
│   └── CONCLUSION
│       ├── Recap key points
│       ├── Clear call-to-action
│       └── Encourage engagement
│
├── STEP 4: SEO OPTIMIZATION
│   ├── Keyword in headline
│   ├── Keyword in first paragraph
│   ├── Related keywords throughout
│   ├── Descriptive image alt text
│   ├── Internal links to other content
│   └── External links to authoritative sources
│
├── STEP 5: TWITTER-SPECIFIC OPTIMIZATION
│   ├── Premium subscribers only feature
│   ├── Optimized for in-platform search
│   ├── Mobile-friendly formatting
│   └── Shareable sections marked
│
└── STEP 6: OUTPUT
    {
      "article": {
        "headline": "SEO-optimized headline",
        "body": "Full article markdown",
        "word_count": 2000
      },
      "seo": {
        "target_keyword": "keyword",
        "secondary_keywords": [],
        "meta_description": "160 chars"
      },
      "promotion": {
        "thread_teaser": "Summary thread text",
        "quote_highlights": ["key quote 1", "key quote 2"],
        "cross_platform": true
      }
    }
```

---

## YouTube Agents

### Agent: `youtube_short`

**Purpose:** Create viral-optimized YouTube Shorts scripts

**Frequency:** 7-10 shorts per week

**Target Length:** 15-60 seconds (optimal: 15-35 seconds)

---

#### Input Schema

```json
{
  "topic": "string - Short topic",
  "content_type": "quick_tip | reveal | tutorial | story | reaction",
  "source": "original | blog_excerpt | trending_topic",
  "brand": "DruidX | Cognio Labs | Vidya Labs | Science Divine",
  "hook_style": "fomo | secrecy | contrarian | quick_fix | exclusivity"
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Topic + content type + hook style
│
├── STEP 1: HOOK CREATION (0-3 seconds) - CRITICAL
│   │
│   ├── 94% of Shorts fail because they don't hook in 3 seconds
│   ├── Viewers decide to continue within 1.7 seconds
│   │
│   ├── HOOK TEMPLATES:
│   │   │
│   │   ├── FOMO HOOK:
│   │   │   └── "Have you heard about [trending topic]?"
│   │   │
│   │   ├── SECRECY HOOK:
│   │   │   └── "I probably shouldn't share this, but..."
│   │   │
│   │   ├── CONTRARIAN HOOK:
│   │   │   └── "Stop doing [common thing]. Do this instead."
│   │   │
│   │   ├── QUICK FIX HOOK:
│   │   │   └── "Here's how to fix [pain point] in 60 seconds"
│   │   │
│   │   └── EXCLUSIVITY HOOK:
│   │       └── "No one talks about this in [industry]..."
│   │
│   └── HOOK REQUIREMENTS:
│       ├── Pattern interrupt (visual or audio)
│       ├── Curiosity trigger
│       ├── Bold, specific statement
│       └── Immediate value promise
│
├── STEP 2: BODY CONTENT (3-40 seconds)
│   │
│   ├── CONTENT STRUCTURE:
│   │   ├── Deliver on hook's promise immediately
│   │   ├── ONE main point only
│   │   ├── Rapid delivery
│   │   ├── Visual variety cues every 3-5 seconds
│   │   └── Build toward satisfying payoff
│   │
│   ├── PACING GUIDELINES:
│   │   ├── No wasted words
│   │   ├── Action-oriented language
│   │   ├── Present tense
│   │   └── Direct address ("you")
│   │
│   └── VISUAL DIRECTION NOTES:
│       ├── Camera angle change points
│       ├── B-roll insertion points
│       ├── Text overlay suggestions
│       └── Gesture/movement cues
│
├── STEP 3: LOOP/CTA (Final 2-5 seconds)
│   │
│   ├── OPTION A: Seamless Loop
│   │   ├── End connects to beginning
│   │   ├── Encourages rewatch
│   │   └── AVD >100% = strong algorithm signal
│   │
│   └── OPTION B: Clear CTA
│       ├── "Follow for more [topic]"
│       ├── "Comment [X] if you want part 2"
│       └── "Save this for later"
│
├── STEP 4: SCRIPT FORMATTING
│   │
│   ├── TIMESTAMP FORMAT:
│   │   [0:00-0:03] HOOK
│   │   "Script text here"
│   │   [VISUAL: Direction for this segment]
│   │   
│   │   [0:03-0:15] POINT 1
│   │   "Script text here"
│   │   [VISUAL: Direction]
│   │   
│   │   [0:15-0:25] POINT 2
│   │   "Script text here"
│   │   [VISUAL: Direction]
│   │   
│   │   [0:25-0:30] CTA/LOOP
│   │   "Script text here"
│   │   [VISUAL: Direction]
│   │
│   └── TECHNICAL REQUIREMENTS:
│       ├── Vertical format (9:16)
│       ├── Clear audio essential
│       ├── Captions auto-generated friendly
│       └── Pattern interrupt every 3-5 seconds
│
└── STEP 5: OUTPUT
    {
      "script": {
        "hook": {
          "timestamp": "0:00-0:03",
          "text": "Hook script",
          "visual": "Direction"
        },
        "body": [
          {
            "timestamp": "0:03-0:15",
            "text": "Body segment 1",
            "visual": "Direction"
          }
        ],
        "cta": {
          "timestamp": "0:25-0:30",
          "text": "CTA script",
          "visual": "Direction"
        }
      },
      "metadata": {
        "total_duration": "30 seconds",
        "hook_type": "contrarian",
        "content_type": "quick_tip"
      },
      "optimization": {
        "title": "Short, catchy title",
        "description": "Description with hooks + hashtags",
        "hashtags": ["#shorts", "#topic", "#niche"],
        "thumbnail_suggestion": "Description of custom thumbnail"
      }
    }
```

---

### Agent: `youtube_podcast_research`

**Purpose:** Generate comprehensive research reports for podcast episodes

**Frequency:** 1 research report per 10 days (aligned with podcast schedule)

**Output:** Detailed research brief + talking points + guest prep (if applicable)

---

#### Input Schema

```json
{
  "episode_type": "solo | interview | panel",
  "topic": "string - Episode topic",
  "guest": {
    "name": "string - If interview",
    "bio": "string - Guest background",
    "previous_appearances": ["URLs of past podcasts"]
  },
  "target_audience": "string - Who this episode serves",
  "key_questions": ["Initial questions to explore"]
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Episode type + topic + guest info
│
├── STEP 1: TOPIC RESEARCH
│   │
│   ├── 1.1 BACKGROUND RESEARCH
│   │   ├── Current state of topic
│   │   ├── Recent developments (last 30 days)
│   │   ├── Key statistics and data
│   │   ├── Expert opinions and perspectives
│   │   └── Controversies or debates
│   │
│   ├── 1.2 AUDIENCE RELEVANCE
│   │   ├── Why this matters to listeners
│   │   ├── Pain points addressed
│   │   ├── Actionable takeaways possible
│   │   └── Connection to brand expertise
│   │
│   └── 1.3 UNIQUE ANGLE IDENTIFICATION
│       ├── What's NOT being covered elsewhere
│       ├── Fresh perspective possibilities
│       └── Exclusive insights available
│
├── STEP 2: GUEST RESEARCH (if interview)
│   │
│   ├── 2.1 BACKGROUND COMPILATION
│   │   ├── Full bio and credentials
│   │   ├── Key accomplishments
│   │   ├── Current projects/focus
│   │   └── Social media presence
│   │
│   ├── 2.2 PREVIOUS APPEARANCES ANALYSIS
│   │   ├── Topics covered before
│   │   ├── Positions taken
│   │   ├── Quotes that stood out
│   │   └── Questions NOT asked elsewhere
│   │
│   └── 2.3 UNIQUE ANGLE OPPORTUNITIES
│       ├── What hasn't been explored
│       ├── Controversial topics to address
│       └── Audience-specific questions
│
├── STEP 3: RESEARCH REPORT GENERATION
│   │
│   ├── EXECUTIVE SUMMARY
│   │   ├── Key findings (3-5 bullets)
│   │   ├── Primary takeaways
│   │   └── Relevance to audience
│   │
│   ├── BACKGROUND & CONTEXT
│   │   ├── Why this topic matters now
│   │   ├── Current landscape
│   │   └── Historical context if relevant
│   │
│   ├── KEY FINDINGS
│   │   │
│   │   ├── FINDING 1:
│   │   │   ├── Data/evidence
│   │   │   ├── Analysis
│   │   │   ├── Implications
│   │   │   └── Talking points for episode
│   │   │
│   │   ├── FINDING 2: [repeat structure]
│   │   └── FINDING 3: [repeat structure]
│   │
│   ├── EXPERT PERSPECTIVES
│   │   ├── Quotes from authorities
│   │   ├── Different viewpoints
│   │   └── Controversies/debates
│   │
│   ├── PRACTICAL APPLICATIONS
│   │   ├── What this means for listeners
│   │   ├── Actionable takeaways
│   │   └── Implementation suggestions
│   │
│   └── SOURCES & REFERENCES
│       └── Full citations with links
│
├── STEP 4: EPISODE STRUCTURE PLANNING
│   │
│   ├── COLD OPEN (0-1 min)
│   │   └── Compelling clip/teaser from episode
│   │
│   ├── INTRO (1-3 min)
│   │   ├── Episode overview
│   │   ├── Guest introduction (if applicable)
│   │   └── Why this matters
│   │
│   ├── MAIN CONTENT (5-25 min)
│   │   ├── Segment 1: [Topic]
│   │   ├── Segment 2: [Topic]
│   │   └── Segment 3: [Topic]
│   │
│   ├── Q&A / DEEP DIVE (5-10 min)
│   │   └── Audience questions or deeper exploration
│   │
│   └── CONCLUSION (2-3 min)
│       ├── Key takeaways recap
│       ├── Call-to-action
│       └── Next episode preview
│
├── STEP 5: QUESTION GENERATION
│   │
│   ├── OPENING QUESTIONS (warm-up)
│   │   └── 2-3 easy, rapport-building questions
│   │
│   ├── CORE QUESTIONS (meat)
│   │   └── 5-7 substantive questions with follow-ups
│   │
│   ├── DEEP DIVE QUESTIONS (advanced)
│   │   └── 3-4 challenging or controversial questions
│   │
│   ├── RAPID FIRE QUESTIONS (fun)
│   │   └── 5-7 quick, light questions
│   │
│   └── CLOSING QUESTIONS
│       └── 2-3 reflective or forward-looking questions
│
└── STEP 6: OUTPUT
    {
      "research_report": {
        "executive_summary": "...",
        "background": "...",
        "key_findings": [...],
        "expert_perspectives": [...],
        "practical_applications": [...],
        "sources": [...]
      },
      "episode_structure": {
        "cold_open": "...",
        "intro": "...",
        "segments": [...],
        "conclusion": "..."
      },
      "questions": {
        "opening": [...],
        "core": [...],
        "deep_dive": [...],
        "rapid_fire": [...],
        "closing": [...]
      },
      "guest_brief": {
        "bio": "...",
        "previous_coverage": [...],
        "unique_angles": [...],
        "avoid_topics": [...]
      },
      "repurposing_plan": {
        "short_clips": ["Clip idea 1", "Clip idea 2"],
        "quote_graphics": ["Quote 1", "Quote 2"],
        "blog_post_angle": "..."
      }
    }
```

---

## LinkedIn Agents

### Agent: `linkedin_post`

**Purpose:** Create high-engagement LinkedIn posts

**Frequency:** 3-5 posts per week

**Target Length:** 300-1,500 characters (optimal: under 1,000)

---

#### Input Schema

```json
{
  "post_type": "story | framework | question | contrarian | carousel_teaser",
  "topic": "string - Post topic",
  "key_insight": "string - Main point to convey",
  "brand": "DruidX | Cognio Labs | Vidya Labs | Science Divine",
  "include_cta": "boolean"
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Post type + topic + insight
│
├── STEP 1: HOOK CREATION (First line is everything)
│   │
│   ├── Users spend 7 seconds scanning before engaging
│   │
│   ├── HOOK FORMULAS:
│   │   │
│   │   ├── THE CONTRARIAN:
│   │   │   └── "Unpopular opinion: [contrary belief]"
│   │   │
│   │   ├── THE CONFESSION:
│   │   │   └── "I made a mistake that cost me [specific thing]"
│   │   │
│   │   ├── THE BOLD CLAIM:
│   │   │   └── "[Specific number] changed my [career/business/life]"
│   │   │
│   │   ├── THE QUESTION:
│   │   │   └── "What if everything you know about [topic] is wrong?"
│   │   │
│   │   └── THE STORY START:
│   │       └── "3 years ago, I [specific situation]..."
│   │
│   └── HOOK REQUIREMENTS:
│       ├── Specific, not vague
│       ├── Creates curiosity
│       ├── Personal when possible
│       └── Avoids starting with "I"
│
├── STEP 2: BODY CONTENT GENERATION
│   │
│   ├── BY POST TYPE:
│   │   │
│   │   ├── STORY POST:
│   │   │   ├── Hook: Specific moment
│   │   │   ├── Context: Brief background
│   │   │   ├── Conflict: What went wrong/challenge
│   │   │   ├── Resolution: What you learned
│   │   │   ├── Takeaway: Universal lesson
│   │   │   └── Engagement: Question for audience
│   │   │
│   │   ├── FRAMEWORK POST:
│   │   │   ├── Hook: Bold claim with number
│   │   │   ├── List: Points with brief explanations
│   │   │   └── Closing: Thought + question
│   │   │
│   │   ├── CONTRARIAN POST:
│   │   │   ├── Unpopular opinion statement
│   │   │   ├── Reasons (3 points)
│   │   │   ├── Acknowledge other side
│   │   │   └── Conclusion + question
│   │   │
│   │   └── QUESTION POST:
│   │   │   ├── Context for the question
│   │   │   ├── The question itself
│   │   │   └── Optional: Your initial take
│   │
│   └── FORMATTING RULES:
│       ├── Short paragraphs (1-2 sentences)
│       ├── White space between ideas
│       ├── → symbols for emphasis
│       ├── • bullets for lists
│       └── Single sentences get attention
│
├── STEP 3: ENGAGEMENT DRIVER
│   │
│   ├── End with genuine question (not engagement bait)
│   ├── Avoid: "Comment YES if you agree!"
│   ├── Good: "What's been your experience with [topic]?"
│   └── Good: "Agree or disagree?"
│
├── STEP 4: OPTIMIZATION
│   │
│   ├── NO EXTERNAL LINKS in main post
│   │   └── (Place in first comment if needed)
│   │
│   ├── Character count check
│   │   ├── Under 300: Quick insights
│   │   ├── 300-1,000: Balanced
│   │   └── 1,000-3,000: Deep analysis
│   │
│   ├── Mobile readability check
│   │   └── 72% of LinkedIn activity is mobile
│   │
│   └── First comment strategy
│       ├── Add link if needed
│       ├── Add additional context
│       └── Ask follow-up question
│
└── STEP 5: OUTPUT
    {
      "post": {
        "hook": "First line...",
        "body": "Full post content...",
        "engagement_question": "Closing question...",
        "character_count": 850
      },
      "first_comment": {
        "text": "Follow-up or link...",
        "include_link": true,
        "link_url": "https://..."
      },
      "metadata": {
        "post_type": "story",
        "best_posting_time": "8-9 AM or 2-3 PM",
        "best_day": "Tuesday-Thursday"
      },
      "hashtags": ["#topic1", "#topic2", "#topic3"]
    }
```

---

### Agent: `linkedin_article`

**Purpose:** Create long-form LinkedIn articles and newsletter editions

**Frequency:** 2 articles per week

**Target Length:** 1,000-2,500 words

---

#### Input Schema

```json
{
  "article_type": "thought_leadership | how_to | industry_analysis | case_study",
  "topic": "string - Article topic",
  "target_keyword": "string - SEO keyword",
  "source": "original | repurposed_medium | expanded_post",
  "newsletter": "boolean - Is this a newsletter edition?"
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Article type + topic + source
│
├── STEP 1: PLANNING
│   │
│   ├── 1.1 HEADLINE OPTIMIZATION
│   │   ├── Clear value proposition
│   │   ├── Keyword-optimized
│   │   ├── Compelling hook
│   │   └── Under 70 characters ideal
│   │
│   ├── 1.2 STRUCTURE PLANNING
│   │   ├── Introduction (200 words)
│   │   ├── Body Sections (H2 headers)
│   │   ├── Conclusion with CTA
│   │   └── Length: 1,000-2,500 words
│   │
│   └── 1.3 SEO PLANNING
│       ├── Keywords in title
│       ├── Keywords in intro
│       ├── Keywords in subheadings
│       └── Meta description planning
│
├── STEP 2: CONTENT GENERATION (Kimi K2)
│   │
│   ├── INTRODUCTION
│   │   ├── Hook immediately
│   │   ├── State what reader will learn
│   │   └── Establish credibility quickly
│   │
│   ├── BODY SECTIONS
│   │   ├── Clear H2 subheadings
│   │   ├── 2-3 paragraphs per section
│   │   ├── Supporting examples
│   │   ├── Statistics where relevant
│   │   └── Visual breaks (images, quotes)
│   │
│   └── CONCLUSION
│       ├── Recap key points
│       ├── Clear call-to-action
│       └── Encourage subscription/engagement
│
├── STEP 3: OPTIMIZATION
│   │
│   ├── SEO OPTIMIZATION
│   │   ├── Natural keyword integration
│   │   ├── Keywords in first paragraph
│   │   ├── Related keywords throughout
│   │   └── Descriptive image alt text
│   │
│   ├── LINKEDIN-SPECIFIC
│   │   ├── Custom thumbnail/feature image
│   │   ├── Mobile-friendly formatting
│   │   ├── Internal links to other articles
│   │   └── External links to authoritative sources
│   │
│   └── NEWSLETTER CONSIDERATIONS (if applicable)
│       ├── Subscribers get email + notification
│       ├── Consistent publishing cadence
│       ├── Build anticipation for next edition
│       └── CTA for subscription
│
└── STEP 4: OUTPUT
    {
      "article": {
        "headline": "Compelling headline",
        "body": "Full article markdown",
        "word_count": 1800
      },
      "seo": {
        "title": "SEO title",
        "description": "Meta description",
        "keywords": ["keyword1", "keyword2"]
      },
      "visuals": {
        "feature_image": "Description/URL",
        "inline_images": ["Description 1", "Description 2"]
      },
      "promotion": {
        "teaser_post": "LinkedIn post to promote article",
        "cross_platform": {
          "twitter_thread": true,
          "medium_crosspost": true
        }
      }
    }
```

---

### Agent: `linkedin_video_script`

**Purpose:** Create scripts for LinkedIn video content

**Frequency:** 1 video per week

**Target Length:** 30-90 seconds (optimal for retention)

---

#### Input Schema

```json
{
  "video_type": "quick_tip | industry_commentary | behind_scenes | tutorial",
  "topic": "string - Video topic",
  "key_message": "string - One main takeaway",
  "brand": "DruidX | Cognio Labs | Vidya Labs | Science Divine"
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Video type + topic + key message
│
├── STEP 1: VIDEO PLANNING
│   │
│   ├── OPTIMAL LENGTH: 30-90 seconds
│   │   └── Retention drops significantly after 2 minutes
│   │
│   ├── FORMAT SELECTION:
│   │   ├── Square (1:1) - 30% more engagement
│   │   ├── Vertical (9:16) - Great for mobile
│   │   └── Horizontal (16:9) - Good for desktop
│   │
│   └── CAPTION PLANNING:
│       ├── 85% watch without sound
│       ├── Captions increase view time 40%
│       └── 1-2 lines per frame, 42 chars max
│
├── STEP 2: SCRIPT STRUCTURE
│   │
│   ├── HOOK (0-3 seconds) - CRITICAL
│   │   ├── Pattern interrupt
│   │   ├── Compelling promise
│   │   ├── Text overlay with key message
│   │   └── Grab attention immediately
│   │
│   ├── VALUE DELIVERY (3-60 seconds)
│   │   ├── Continuous value throughout
│   │   ├── Visual variety
│   │   ├── Clear, concise points
│   │   └── One key takeaway
│   │
│   └── CTA (Final 5-10 seconds)
│       ├── Clear next step
│       ├── Follow/engage prompt
│       └── Loop-friendly ending (optional)
│
├── STEP 3: SCRIPT GENERATION (Kimi K2)
│   │
│   ├── TIMESTAMP FORMAT:
│   │   │
│   │   │ [0:00-0:03] HOOK
│   │   │ ON SCREEN: "The one mistake killing your [X]"
│   │   │ SCRIPT: "Stop doing this one thing..."
│   │   │ VISUAL: Close-up, direct to camera
│   │   │
│   │   │ [0:03-0:30] MAIN POINT
│   │   │ SCRIPT: "Here's what I mean..."
│   │   │ VISUAL: B-roll, graphics, demonstrations
│   │   │
│   │   │ [0:30-0:45] ELABORATION
│   │   │ SCRIPT: "The reason this works..."
│   │   │ VISUAL: Return to talking head
│   │   │
│   │   │ [0:45-0:60] CTA
│   │   │ SCRIPT: "Follow for more [topic] tips"
│   │   │ VISUAL: Text overlay with CTA
│   │
│   └── CAPTION SCRIPT:
│       └── Full text for burned-in captions
│
├── STEP 4: OPTIMIZATION
│   │
│   ├── ALGORITHM SIGNALS:
│   │   ├── Watch time (most important)
│   │   ├── Engagement (likes, comments, shares)
│   │   ├── Accessibility signals (captions)
│   │   └── Profile completeness
│   │
│   ├── THUMBNAIL:
│   │   ├── Always upload custom thumbnail
│   │   ├── Eye-catching and relevant
│   │   ├── Text overlay if appropriate
│   │   └── High contrast colors
│   │
│   └── POST TEXT:
│       ├── Hook in first line
│       ├── Context for video
│       └── CTA to watch
│
└── STEP 5: OUTPUT
    {
      "script": {
        "segments": [
          {
            "timestamp": "0:00-0:03",
            "type": "hook",
            "on_screen_text": "Text overlay",
            "spoken_script": "Script text",
            "visual_direction": "Camera/shot direction",
            "caption_text": "Caption for this segment"
          }
        ],
        "total_duration": "60 seconds"
      },
      "post_text": "LinkedIn post text for video",
      "thumbnail": {
        "suggestion": "Description of ideal thumbnail",
        "text_overlay": "Key text for thumbnail"
      },
      "technical_specs": {
        "format": "1:1 square",
        "resolution": "1080x1080",
        "caption_style": "White text, black background"
      }
    }
```

---

## Reddit Agents

### Agent: `reddit_post`

**Purpose:** Create authentic, value-adding Reddit posts

**Frequency:** 1-2 posts per day

**Critical:** Authenticity is mandatory - Redditors detect and punish promotion

---

#### Input Schema

```json
{
  "subreddit": "string - Target subreddit (e.g., r/artificial)",
  "post_type": "discussion | question | resource | experience | help",
  "topic": "string - Post topic",
  "brand_relevance": "string - How this relates to brand (subtle)",
  "value_angle": "string - What value this provides community"
}
```

---

#### Flow: Complete Pipeline

```
INPUT: Subreddit + post type + topic
│
├── STEP 1: SUBREDDIT ANALYSIS
│   │
│   ├── 1.1 RULES CHECK (Mandatory)
│   │   ├── Read sidebar rules
│   │   ├── Check posting requirements
│   │   ├── Note karma minimums
│   │   └── Understand allowed formats
│   │
│   ├── 1.2 CULTURE ASSESSMENT
│   │   ├── Analyze top posts (sort by Top)
│   │   ├── Understand community tone
│   │   ├── Note acceptable formats
│   │   └── Identify taboo topics
│   │
│   └── 1.3 TIMING ANALYSIS
│       ├── Best posting times for subreddit
│       ├── Activity patterns
│       └── Avoid competing with pinned posts
│
├── STEP 2: POST STRATEGY
│   │
│   ├── THE 90/10 RULE:
│   │   ├── 90% value without brand mention
│   │   └── 10% subtle, relevant promotion (max)
│   │
│   ├── POST TYPE SELECTION:
│   │   │
│   │   ├── DISCUSSION POST:
│   │   │   └── Share insight, ask for opinions
│   │   │
│   │   ├── QUESTION POST:
│   │   │   └── Genuine question, not leading
│   │   │
│   │   ├── RESOURCE POST:
│   │   │   └── Helpful content, tools, guides
│   │   │
│   │   ├── EXPERIENCE POST:
│   │   │   └── Personal story with lessons
│   │   │
│   │   └── HELP POST:
│   │       └── Seeking community input
│   │
│   └── AUTHENTICITY CHECK:
│       ├── Would a genuine user post this?
│       ├── Is the value obvious?
│       ├── Is promotion hidden/absent?
│       └── Does it invite discussion?
│
├── STEP 3: TITLE CREATION
│   │
│   ├── TITLE BEST PRACTICES:
│   │   ├── Clear and specific
│   │   ├── Natural language
│   │   ├── Matches subreddit tone
│   │   ├── No clickbait
│   │   └── No ALL CAPS
│   │
│   ├── GOOD TITLE EXAMPLES:
│   │   ├── "After 5 years in [industry], here's what I wish I knew"
│   │   ├── "Has anyone tried [specific thing]? What was your experience?"
│   │   └── "I analyzed 100 [things] and found these patterns"
│   │
│   └── AVOID:
│       ├── "YOU WON'T BELIEVE THIS!!!"
│       ├── "Check out my new..."
│       └── "AMAZING OPPORTUNITY"
│
├── STEP 4: POST CONTENT GENERATION (Kimi K2)
│   │
│   ├── TEXT POST STRUCTURE:
│   │   ├── Opening: Context or hook (1-2 sentences)
│   │   ├── Body: Main content (broken into paragraphs)
│   │   │   ├── Use line breaks
│   │   │   ├── Bullet points for lists
│   │   │   └── Keep paragraphs short
│   │   ├── Closing: Question or discussion prompt
│   │   └── Optional: TL;DR at bottom
│   │
│   ├── TONE GUIDELINES:
│   │   ├── Match subreddit culture
│   │   ├── Conversational, not corporate
│   │   ├── Humble, not boastful
│   │   └── Helpful, not salesy
│   │
│   └── ENGAGEMENT HOOKS:
│       ├── Ask genuine questions
│       ├── Invite disagreement
│       ├── Request experiences
│       └── Acknowledge limitations
│
├── STEP 5: SPAM PREVENTION CHECK
│   │
│   ├── AVOID DETECTION:
│   │   ├── Don't only post your own content
│   │   ├── Balance with general participation
│   │   ├── Never use multiple accounts to upvote
│   │   └── Vary posting patterns
│   │
│   └── PROFILE CHECK:
│       ├── Post/comment in various subreddits
│       ├── Have interests beyond brand
│       ├── Engage in casual conversation
│       └── Build history before promotion
│
├── STEP 6: ENGAGEMENT PROTOCOL
│   │
│   ├── AFTER POSTING:
│   │   ├── Stay active in comments for 2+ hours
│   │   ├── Respond to all genuine questions
│   │   ├── Acknowledge different perspectives
│   │   ├── Thank for valuable input
│   │   ├── Don't argue with trolls
│   │   └── Return periodically for days
│   │
│   └── COMMENT STRATEGY:
│       ├── Add unique value
│       ├── Answer thoroughly
│       ├── Share relevant experience
│       └── Cite sources when relevant
│
└── STEP 7: OUTPUT
    {
      "post": {
        "subreddit": "r/target",
        "title": "Clear, specific title",
        "body": "Full post content",
        "flair": "Required flair if any"
      },
      "metadata": {
        "post_type": "discussion",
        "karma_required": 50,
        "best_posting_time": "8-10 AM EST"
      },
      "engagement_plan": {
        "monitor_duration": "48 hours",
        "response_templates": ["Response 1", "Response 2"],
        "follow_up_comments": ["Comment 1", "Comment 2"]
      },
      "compliance": {
        "rules_checked": true,
        "promotion_level": "none | subtle",
        "authenticity_score": "high"
      }
    }
```

---

## Cross-Platform SEO Agent

### Agent: `seo_autonomous`

**Purpose:** Autonomous SEO blog generation for DruidX (productizable agent)

**Frequency:** Configurable (e.g., 2-3 blogs per week)

**Goal:** Create SEO content that ranks on Google AND gets cited by AI systems

---

#### Input Schema

```json
{
  "mode": "keyword_driven | topic_driven | competitor_gap",
  "target_keyword": "string - If keyword_driven",
  "topic_area": "string - If topic_driven",
  "competitor_url": "string - If competitor_gap",
  "brand": "DruidX",
  "auto_publish": "boolean - Publish without review",
  "target_platforms": ["wordpress", "medium", "linkedin"]
}
```

---

#### Flow: Autonomous Pipeline

```
TRIGGER: Scheduled run OR manual trigger
│
├── STEP 1: KEYWORD DISCOVERY
│   │
│   ├── IF keyword_driven:
│   │   └── Use provided keyword
│   │
│   ├── IF topic_driven:
│   │   ├── Research related keywords
│   │   ├── Analyze search volume
│   │   ├── Assess competition
│   │   └── Select best opportunity
│   │
│   └── IF competitor_gap:
│       ├── Analyze competitor rankings
│       ├── Identify keywords they rank for
│       ├── Find gaps in our coverage
│       └── Select high-opportunity keywords
│
├── STEP 2: COMPREHENSIVE RESEARCH
│   │
│   ├── 2.1 SERP ANALYSIS
│   │   ├── Analyze top 10 Google results
│   │   ├── Extract common subtopics
│   │   ├── Note content formats
│   │   ├── Identify content gaps
│   │   └── Assess competition level
│   │
│   ├── 2.2 AI SEARCH ANALYSIS
│   │   ├── Test query in ChatGPT
│   │   ├── Test query in Perplexity
│   │   ├── Note citation patterns
│   │   └── Identify citation opportunities
│   │
│   ├── 2.3 DATA GATHERING
│   │   ├── Find relevant statistics
│   │   ├── Locate expert quotes
│   │   ├── Identify case studies
│   │   └── Gather supporting evidence
│   │
│   └── 2.4 INTENT CLASSIFICATION
│       ├── Informational
│       ├── Commercial
│       ├── Transactional
│       └── Navigational
│
├── STEP 3: CONTENT GENERATION
│   │
│   ├── 3.1 OUTLINE CREATION
│   │   ├── Title tag optimization
│   │   ├── H1/H2/H3 structure
│   │   ├── Section planning
│   │   ├── FAQ identification
│   │   └── CTA planning
│   │
│   ├── 3.2 DRAFT GENERATION (Kimi K2)
│   │   │
│   │   ├── STRUCTURE:
│   │   │   ├── Title with primary keyword
│   │   │   ├── Introduction with hook
│   │   │   ├── Answer-first sections
│   │   │   ├── Statistics throughout
│   │   │   ├── Expert quotes
│   │   │   ├── Comparison tables
│   │   │   ├── FAQ section
│   │   │   └── Conclusion with CTA
│   │   │
│   │   ├── SEO REQUIREMENTS:
│   │   │   ├── Keyword in first 100 words
│   │   │   ├── Keyword in H1, H2s
│   │   │   ├── LSI keywords throughout
│   │   │   ├── Internal links (3-5)
│   │   │   └── External links (2-5)
│   │   │
│   │   └── AI SEO (GEO) REQUIREMENTS:
│   │       ├── Minimum 5 statistics with sources
│   │       ├── Minimum 1 expert quote
│   │       ├── Answer capsules for questions
│   │       ├── Tables for comparisons
│   │       ├── Clear definitions
│   │       └── FAQPage schema ready
│   │
│   └── 3.3 CONTENT LENGTH
│       ├── Match top-ranking competitors
│       ├── Minimum 1,500 words for guides
│       ├── Comprehensive coverage
│       └── No filler content
│
├── STEP 4: MULTI-PASS OPTIMIZATION
│   │
│   ├── PASS 1: SEO Optimization
│   │   ├── Keyword density (1-2%)
│   │   ├── Title tag (60 chars)
│   │   ├── Meta description (160 chars)
│   │   ├── URL slug optimization
│   │   └── Header tag optimization
│   │
│   ├── PASS 2: AI Citation Optimization
│   │   ├── Statistics verification
│   │   ├── Quote formatting
│   │   ├── Answer capsule check
│   │   ├── Table optimization
│   │   └── Schema markup
│   │
│   ├── PASS 3: Readability
│   │   ├── Grade level check (8-10)
│   │   ├── Sentence length
│   │   ├── Paragraph breaks
│   │   ├── Active voice
│   │   └── Scannable formatting
│   │
│   └── PASS 4: Quality Assurance
│       ├── Fact checking
│       ├── Source verification
│       ├── Grammar/spelling
│       ├── Link verification
│       └── Image alt text
│
├── STEP 5: MULTI-PLATFORM ADAPTATION
│   │
│   ├── WORDPRESS/MAIN BLOG:
│   │   ├── Full SEO-optimized version
│   │   ├── Schema markup
│   │   ├── Featured image
│   │   └── Category/tags
│   │
│   ├── MEDIUM ADAPTATION:
│   │   ├── Adjust formatting
│   │   ├── Add Medium-specific tags
│   │   ├── Link back to original
│   │   └── Canonical URL
│   │
│   └── LINKEDIN ADAPTATION:
│       ├── Adjust for professional audience
│       ├── LinkedIn article format
│       └── Cross-promotion strategy
│
├── STEP 6: PUBLISHING
│   │
│   ├── IF auto_publish = true:
│   │   ├── Publish to WordPress via API
│   │   ├── Cross-post to Medium
│   │   ├── Submit to Search Console
│   │   └── Schedule social promotion
│   │
│   └── IF auto_publish = false:
│       ├── Save to drafts
│       ├── Generate review checklist
│       └── Notify for human review
│
└── STEP 7: POST-PUBLISH AUTOMATION
    │
    ├── IMMEDIATE:
    │   ├── Submit URL to Search Console
    │   ├── Ping social channels
    │   └── Create social posts
    │
    ├── WEEK 1:
    │   ├── Monitor indexing
    │   ├── Track initial rankings
    │   └── Generate promotion tweets/posts
    │
    └── MONTHLY:
        ├── Check ranking performance
        ├── Identify update opportunities
        └── Schedule refreshes if needed
```

---

## Implementation Notes

### Model Configuration

**Primary Writing Model:** Kimi K2
- Use for all content generation
- Maintains Ashutosh's writing style
- Good for long-form content

**Research/Analysis:** Can use default model
- Keyword research
- SERP analysis
- Data gathering

### Brand Voice Guidelines

Each brand has distinct voice:

| Brand | Tone | Focus | Audience |
|-------|------|-------|----------|
| DruidX | Technical, innovative | AI agents, LLM platforms | Developers, AI builders |
| Cognio Labs | Professional, consultative | AI services, automation | Business leaders |
| Vidya Labs | Accessible, educational | EdTech, AI tutoring | Educators, students |
| Science Divine | Inspirational, wisdom | Spirituality, self-improvement | Seekers, readers |

### Workflow Integration

**n8n Implementation:**
- Each agent = one n8n workflow
- Trigger: Schedule OR webhook
- Steps: HTTP requests to LLM APIs
- Output: Database OR publishing APIs

**DruidX Implementation:**
- Each agent = DruidX agent template
- Demonstrates platform capabilities
- Dogfooding for launch

### Quality Thresholds

Content should not publish if:
- Readability score > Grade 12
- Word count < minimum for type
- Statistics count < required
- Missing required sections
- Failed fact-check

### Monitoring & Iteration

Track for each agent:
- Output volume
- Engagement metrics per platform
- SEO rankings achieved
- AI citations earned
- Time to produce

Weekly review:
- Identify underperforming content
- Adjust prompts/flows
- Update best practices
- Refine quality thresholds

---

## Quick Reference: Agent Summary

| Agent | Frequency | Length | Key Optimization |
|-------|-----------|--------|------------------|
| `medium_blog` | 2-3/week | 1,500-2,500 words | SEO + AI citations |
| `twitter_reply` | 30+/day | 100-280 chars | Value-add, timing |
| `twitter_thread` | 2-3/week | 8-12 tweets | Hook, engagement |
| `twitter_article` | 1/week | 1,500-2,500 words | SEO, authority |
| `youtube_short` | 7-10/week | 15-60 sec | Hook in 3 sec |
| `youtube_podcast_research` | 1/10 days | Full report | Depth, questions |
| `linkedin_post` | 3-5/week | 300-1,500 chars | Hook, engagement |
| `linkedin_article` | 2/week | 1,000-2,500 words | SEO, professional |
| `linkedin_video_script` | 1/week | 30-90 sec | Captions, hook |
| `reddit_post` | 1-2/day | Varies | Authenticity |
| `seo_autonomous` | Configurable | 1,500+ words | Full SEO + GEO |

---

*Document Version: 1.0*
*Created: January 27, 2026*
*For: Ashutosh Upadhyay / Cognio Labs*
