# Techie Camp — Product Brief
**December 2, 2026 | Version 4 | Founder discussion and implementation handoff**

## Vision
Help international technology professionals visiting Silicon Valley make meaningful connections and discover employment opportunities before their limited visit ends. Connect global talent with recruiters, engineers, founders and employers through a welcoming, practical platform.

## Discovery from networking
The founder spoke with international visitors, including people from Italy and Argentina, at a technology mixer. Several described short visits, a desire to find employers willing to sponsor work visas, and difficulty reaching company insiders quickly. They wanted a way to tap a profile and request an informal coffee meeting. Positive feedback is an early qualitative signal, not proof of market demand.

## 1. Find Your Future in Tech
**Global Talent. Local Connections. New Opportunities.**

**New Job Opportunities — Updated Weekly**

Techie Camp helps international engineers, developers and researchers discover technology employers, startups, career opportunities and potential U.S. visa sponsorship pathways in Silicon Valley and beyond.

### Sponsorship directory
- Search/filter by company, location, engineering specialty, visa type and sponsorship verification status.
- Listing fields: company, job title, location, specialty, salary range if published, visa type if stated, sponsorship evidence, direct application URL, source, last verified date and status.
- Distinguish explicit sponsorship for a current opening, historical employer sponsorship, unknown sponsorship and no sponsorship. Never present historical filings as proof of an active opportunity.
- Review openings weekly, remove or archive expired listings, and display last-checked dates. Publish the weekly update promise only once the workflow is operational.
- Initial research targets (not verified current openings): OpenAI, Anthropic (Claude), Salesforce, NVIDIA, Google, Microsoft, Apple, Meta, Amazon, Databricks, Scale AI, Stripe, Perplexity, Anysphere, Figure AI, Cerebras, Together AI, Cloudflare, Snowflake, CrowdStrike and Palo Alto Networks.
- Initial specialties to research: AI/ML, software, data, cloud infrastructure, cybersecurity, robotics and hardware engineering. Do not claim current demand without evidence.

### Immigration and career resources
Explain H-1B specialty occupations, O-1A extraordinary ability, J-1 eligible exchange programs, L-1 eligible intracompany transfers, E-3 for eligible Australians and TN for eligible Canadians/Mexicans. H-2B is generally not the typical route for software engineers. Eligibility varies; a 90-day visitor/ESTA stay does not itself authorize employment. Direct users to qualified immigration counsel.

Research sources: [USCIS](https://www.uscis.gov/), USCIS H-1B Employer Data Hub, [MyVisaJobs](https://www.myvisajobs.com/), [H1BGrader](https://h1bgrader.com/), [Wellfound](https://wellfound.com/), [Y Combinator Jobs](https://www.ycombinator.com/jobs), and official employer career pages. Include incubators, accelerators and networking resources.

## 2. Techie Coffee Connect Lab
**Connecting global talent with Silicon Valley, one coffee at a time.**

Your time in Silicon Valley is limited. Make every connection count.

- Discover recruiters, engineers, industry professionals and startup founders by company, specialty and availability.
- Initial outreach targets: Anthropic, OpenAI, Salesforce, NVIDIA, Google, Meta, Databricks, Perplexity and emerging startups.
- Professional profiles: name, company, role, specialty, public professional link, optional sponsorship recruiting experience, participation and availability status.
- Visitors may optionally share their visit dates, interests, experience, portfolio and availability.
- Tap **Request a Coffee Chat** to send a short introduction, meeting purpose and proposed times. Recipient accepts, declines or proposes another time; meeting details are shared after acceptance.
- Invite recruiters and other professionals to register free as founding participants. Only mark people available for coffee chats if they opt in. Public professional links are not evidence of participation; do not publish private contact information or scrape restricted sources.
- Review directory accuracy weekly. Include reporting, blocking, request limits and notification preferences. Encourage meetings in public places.

## 3. Video Business Card — new feature
**Create Your Video Profile**

Introduce yourself. Share your interests. Tell the community what you are currently working on.

### Proposed user flow
1. Tap Create Your Video Profile.
2. Record or upload a short video answering: Who are you? What are your professional interests? What are you currently working on?
3. Preview, add/edit captions, choose visibility, and publish.
4. Generate a QR code linking to a shareable video profile page. Allow copying the link and sharing the QR code at mixers, coffee meetings and conferences.
5. Allow updating the video without changing the profile URL, or disabling the shared link and deleting the video.

Suggested defaults (not founder-approved requirements): 30–60 seconds, optional name/title/company/portfolio, mobile-first playback, captions, no autoplay with sound, and explicit consent before publishing. QR code contains a URL, not the video or sensitive personal information. Public/unlisted/private visibility should be clearly explained; unlisted links can be forwarded. A disabled link must stop serving the video.

## 4. Techie Build Lab
**Find your team. Share your vision. Build together.**

A collaborative digital workspace where global tech talent can form teams, exchange ideas, write code and turn innovative concepts into real-world projects, wherever they are.

- **Create Your Team:** Create a team, invite members, define roles and find collaborators by skills and interests.
- **Pitch Your Idea:** Describe a project, desired skills and whether recruitment is open.
- **Collaborative Code Space:** Provide a shared project workspace with GitHub repository linking and optional cloud development integrations. Evaluate real-time editing and AI coding assistance after inspecting the existing stack; do not imply these integrations already exist.
- **Project Workspace:** Brainstorm, share resources, assign tasks and track progress. Enable remote collaboration after visitors return home.
- **Project Showcase:** Add a dedicated tab and a **Share Your Project** button. Accept a GitHub repository, live app, website or prototype URL, project title, short description, tech stack, stage (idea, in progress, completed), and whether collaborators are wanted. Allow editing and removal. Validate links and avoid exposing private repositories or credentials.
- **Visibility:** Let owners explicitly choose who can see a project; recommended default is private until shared, pending founder approval. Public showcases can help members demonstrate skills to recruiters, teammates and investors.

Suggested entities: Team, TeamMember, TeamInvitation, Project, ProjectLink, Task. Enforce membership and role permissions server-side. Start with team creation, invitations, project links and showcase; add integrated coding environments later. Acceptance: members can create a team, invite collaborators, submit a project URL, control visibility and collaborate on project tasks; nonmembers cannot access private workspaces.

## 5. Techie Help Lab
**Stuck on a problem? Connect with an expert.**

An on-demand technical help service combining a standby AI chatbot with access to participating IT professionals for troubleshooting, coding questions and suggestions.

- **Ask for Help:** A floating chat icon accessible throughout Techie Camp, especially in Build Lab. Users describe the issue, technology, error and desired outcome.
- **Instant AI Assistance:** Provide initial troubleshooting suggestions and clearly identify AI-generated responses. The chatbot is intended to be available around the clock, subject to service uptime.
- **Connect with an Expert:** Match requests to opted-in professionals by specialty and availability. Let users request a live chat or leave a support request when nobody is available. Show actual availability; never guarantee 24/7 human support.
- **Live Collaboration:** With explicit consent, share relevant code snippets, screenshots or screen-sharing sessions using supported integrations. Warn users not to share passwords, API keys, confidential employer code or personal data. Do not grant remote device access by default.
- **Become a Techie Mentor:** Professionals can register their expertise, availability and willingness to accept requests. Include profile review, blocking, reporting and session feedback.
- **Support history:** Let users track open, accepted, resolved and closed requests and control retention of shared material.

Suggested initial model: voluntary peer assistance; paid consultations are a possible later option, not an approved requirement. Start with AI chat and asynchronous expert requests, then add live collaboration after evaluating the existing stack and security requirements.

Suggested entities: MentorProfile, SupportRequest, SupportMessage, SupportAttachment and SupportSession. Enforce participant-only access and explicit sharing permissions. Acceptance: users can ask for AI help, request a human expert, see accurate request status, and close or report a session; experts can opt in, accept or decline requests, and set availability.

## 6. Website and mobile app — campsite experience

Build both a website and a mobile app with consistent branding and shared account data. The founder's chosen colors are blue, green and white. The homepage should display **Techie Camp**, a welcoming blurb and an illustrated campsite with small, clickable tents representing the labs.

**Proposed homepage copy:** Your gateway to Silicon Valley. Connect with global talent, discover opportunities and build something together.

### Navigation and visual design
- Career & Visa tent: Find Your Future in Tech.
- Coffee tent: Techie Coffee Connect Lab.
- Build tent: Techie Build Lab, including Project Showcase.
- Help tent: Techie Help Lab.
- Events tent: Explore Events in San Francisco and Silicon Valley.
- A prominent **Create Your Profile** panel beside the campsite on desktop; stack it prominently on mobile. Include video profile and QR sharing.
- Keep the public homepage open for exploration. Show a lock and clear upgrade explanation on premium features. Provide accessible text navigation alongside the illustrated tents, keyboard focus, sufficient contrast and touch-friendly targets.
- Suggested design direction: blue headings and tents, green landscape and accents, white backgrounds. Exact shades and artwork remain design proposals.

### Membership model (founder requirements)

| Feature | Free | Subscription |
|---|---|---|
| Personal profile and video business card | Included | Included |
| Shareable profile QR code | Included | Included |
| Browse local events by interests | Included | Included |
| Visa sponsorship directory and premium visa information | Not included | Included |
| Team creation and collaboration, coding workspace | Not included | Included |
| Techie Help Lab chatbot | Not included | Included |
| Requests for available IT professionals | Not included | Included; live consultation fees undecided |
| Coffee Connect Lab | Tier undecided | Tier undecided |
| Project Showcase | Tier undecided | Tier undecided |

Public official immigration resources may remain accessible as a proposed trust-building measure; confirm with founder. Do not assume a subscription price, billing interval, trial, or payment provider. Recruiter/mentor participation and any separate expert fees require confirmation. Premium members retain free features.

### Events discovery (free)
Allow users to explore San Francisco and Silicon Valley technology events suited to their interests, such as AI, startups, engineering and networking. Suggested filters: date, location, specialty, event format and cost. Display organizer, source link, date/time, venue, and last checked date. Link to official registration; do not imply registration is completed in Techie Camp. Use verified event sources and respect provider terms; do not invent events.

### Subscription implementation
Inspect existing authentication and billing before selecting a provider. Suggested entities: Event, Interest, Subscription, Entitlement. Enforce premium permissions on the server as well as in the interface. Handle checkout, verified billing events, renewal, cancellation and expiry; provide clear pricing and cancellation terms before purchase. Do not charge users until a payment flow and pricing are approved. Define data retention and export access when a subscription ends; do not silently delete user projects. Test free access to profiles and events, premium access to paid labs, blocked direct API access for free users, and mobile navigation.

## 7. Proposed MVP implementation
Preserve any existing Techie Camp architecture; no technology stack has been selected in this discussion. Inspect the repository before modifying it.

Suggested navigation: Home | Events | Tech Careers | Coffee Connect Lab | Build Lab | My Profile, plus a persistent Help Lab chat entry point and membership settings.

Suggested entities:
- User: id, role, display_name, specialty, bio, optional visit dates, visibility.
- Company: id, name, website, careers_url.
- Job: id, company_id, title, location, specialty, salary, visa_type, sponsorship_status, evidence_url, application_url, verified_at, status.
- Professional: id, user_id (optional for public directory), company_id, role, public_profile_url, opt_in, availability, verified_at.
- CoffeeRequest: id, sender_id, recipient_id, message, proposed_times, status, accepted_time.
- VideoProfile: id, user_id, media_key, captions, visibility, share_token, published_at, revoked_at.

Suggested build order (revised to establish the free experience and membership foundations first):
0. Shared website/app design, campsite navigation, authentication, free profile and events discovery, and entitlement model.
1. Career directory, search filters and administrator verification workflow.
2. Opt-in professional directory and coffee request workflow.
3. Video upload/recording, secure storage, playback and QR sharing.
4. Build Lab team creation, project workspace and Project Showcase.
5. Help Lab chatbot, mentor registration and expert request workflow.
6. Weekly review queue, moderation, reporting and analytics.

### Acceptance criteria
- Unverified listings cannot appear as confirmed sponsorship opportunities.
- Visitors can filter opportunities and open original job postings.
- Only opted-in participants can receive in-app coffee requests; requests require acceptance before a meeting is confirmed.
- A user can record/upload, preview, publish and share a video profile via a scannable QR code; unauthorized viewers cannot access private videos; revoked links cease working.
- Help Lab distinguishes AI assistance from human support, shows actual expert availability and protects private support content.
- Weekly review dates are visible; stale listings are flagged or archived.
- Mobile-friendly, accessible interfaces; authentication, access control, rate limiting, secure media upload, deletion and abuse reporting.

### Success measures (proposed)
Verified sponsorship listings, freshness of listings, participating professionals, coffee requests accepted, meetings reported, video profiles created, QR link visits, expert requests accepted and support requests resolved. Collect only necessary analytics and avoid tracking sensitive immigration details without a clear need and consent.

## Broader founder discussion
The mixer also prompted a philosophical conversation about AI, efficiency, reducing corruption and inequity, and meeting human needs. This is background inspiration, not a product requirement. Techie Camp should preserve user choice, consent and human accountability.

## Open decisions and limitations
No live vacancies, recruiter identities, sponsorship commitments or company partnerships were verified during this discussion. No app code has been changed. Decide on geographic scope beyond the Bay Area, account roles, video limits and hosting, moderation, weekly research ownership, recruiter outreach, mentor verification, support retention, AI provider and any paid consultation model before launch. Proposed implementation details are suggestions, not final founder decisions.

## Claude Code handoff
Review the existing repository and this brief. Preserve existing functionality and design. Identify reusable components, data models, authentication and integrations. Propose a phased implementation plan for all five features, including the website and mobile app, blue/green/white campsite design, clickable tents, free and subscription entitlements, event discovery, migrations, permissions, tests and deployment considerations. Flag unresolved decisions before implementing consequential changes. Do not invent live job listings, events, recruiter participation, working integrations or available human experts.
