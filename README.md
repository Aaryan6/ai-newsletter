## AI Weekly Newsletter App

### Goal
Provide personalized, curated AI news and insights relevant to users' specific industries and interests, positioning the platform as their go-to AI knowledge source.

### Core Features
1. **Subscription Management**
   - Email signup form
   - Interest category selection (checkboxes)
   - Industry dropdown
   - Frequency preference (weekly default)
   - Email verification

2. **Interest Categories**
   - Marketing & Sales
   - Healthcare & Medicine
   - Finance & Banking
   - Technology & Development
   - Manufacturing & Operations
   - Education & Training
   - Legal & Compliance
   - HR & Talent Management
   - General AI News

3. **Content Generation**
   - Fetch news from multiple sources
   - AI-powered filtering based on user interests
   - Summarize articles (3-4 sentences each)
   - Categorize by relevance
   - Add "Why this matters" context

4. **Newsletter Features**
   - 5-7 curated articles per newsletter
   - Featured story of the week
   - Quick tips section
   - Tool/resource recommendation
   - Call-to-action for courses/products

5. **User Dashboard**
   - Manage subscriptions
   - Update interest preferences
   - View past newsletters archive
   - Pause/resume subscription
   - Unsubscribe option

6. **Analytics (Admin)**
   - Open rates
   - Click-through rates
   - Popular categories
   - User engagement metrics

### Tech Stack
- **Framework:** Next.js 15+ (App Router)
- **Database:** Supabase
- **Email Service:** Resend or SendGrid
- **News APIs:** 
  - NewsAPI.org
  - Google News RSS feeds
  - Bing News API (backup)
- **AI:** OpenAI API for summarization and filtering
- **Cron Jobs:** Supabase cron service
- **Email Templates:** React Email
- **Authentication:** Supabase

### Design Layout

#### Landing Page
```
Header: Logo | About | Pricing | Login

Hero Section:
  - Headline: "Stay Ahead with AI News That Matters to You"
  - Subheadline: "Weekly curated AI insights for your industry"
  - Email signup form (inline)
  - Trust badges: "Join 10,000+ professionals"

Sample Newsletter Preview:
  - Mockup of newsletter
  - Highlight personalization aspect

Interest Selection Preview:
  - Interactive category selector
  - "See what you'll get" visualization

Testimonials:
  - 3-4 user quotes with photos
  - Industry/role labels

CTA Section:
  - "Get Your First Newsletter This Friday"
  - Signup form

Footer: Privacy Policy | Terms | Unsubscribe
```

#### Signup Flow
```
Step 1: Email Input
  - Large email field
  - "Continue" button
  - Privacy assurance text

Step 2: Interest Selection
  - Grid of category cards with icons
  - Multi-select checkboxes
  - "Select at least 2" guidance
  - Industry dropdown

Step 3: Confirmation
  - Success message
  - "Check your email to verify"
  - Preview of what to expect
  - Social share options
```

#### User Dashboard
```
Layout: Sidebar + Main Content

Sidebar:
  - Profile section
  - Navigation: Overview | Preferences | Archive | Account
  - Unsubscribe link

Main Content (Preferences View):
  - Interest categories (editable checkboxes)
  - Industry selector
  - Email frequency toggle
  - Pause subscription button
  - Save changes button

Archive View:
  - List of past newsletters
  - Date | Subject line | Preview
  - "View in browser" links
  - Search/filter by date
```

#### Email Template
```
Header:
  - Logo
  - "Your Weekly AI Digest" with date
  - Personalized greeting

Featured Story:
  - Large image
  - Headline
  - 4-5 sentence summary
  - "Read more" link

Main Articles (5-7):
  - Section headers by category
  - Article title
  - Source + date
  - 3-4 sentence summary
  - "Read full article" link

Quick Tips Section:
  - 2-3 actionable tips
  - Related to user's interests

Tool/Resource of the Week:
  - Brief description
  - Why it's useful
  - Link to try it

Footer:
  - Update preferences link
  - View in browser link
  - Unsubscribe link
  - Social links
  - Company info
```

### Automation Workflow
1. **Content Collection (Runs 2x daily)**
   - Fetch news from APIs based on all active categories
   - Store in database with metadata
   - Tag by category and relevance

2. **Newsletter Generation (Runs Friday mornings)**
   - Query users scheduled for newsletter
   - For each user:
     - Fetch articles matching their interests
     - Use AI to rank by relevance
     - Select top 5-7 articles
     - Generate summaries if needed
     - Add personalized intro
   - Queue emails for sending

3. **Email Sending (Staggered)**
   - Send in batches to avoid spam flags
   - Track opens and clicks
   - Handle bounces and unsubscribes

---
