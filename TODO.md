# Stress Test Web App - TODO

## Project Overview
Building a client-side stress assessment web app using Astro, based on the Dartmouth EAP Life Changes Stress Test and Holmes-Rahe Stress Inventory. The app will be deployed to Cloudflare Workers at stress.sjg.io.

## Development Tasks

### ✅ Phase 1: Project Setup
- [x] Create Astro project with minimal template
- [x] Install and configure Tailwind CSS
- [x] Set up project structure

### 🔄 Phase 2: Core Application Structure
- [ ] Create main layout component with Tailwind styling
- [ ] Build home page with app introduction
- [ ] Create stress test questionnaire page
- [ ] Build results page with scoring and interpretation
- [ ] Add navigation between pages

### 📋 Phase 3: Stress Test Implementation
- [ ] Implement Dartmouth EAP Life Changes Stress Test questions
- [ ] Implement Holmes-Rahe Stress Inventory questions
- [ ] Create scoring algorithm for both tests
- [ ] Add form validation and user input handling
- [ ] Store results in localStorage for persistence

### 🎨 Phase 4: UI/UX Design
- [ ] Design modern, accessible interface
- [ ] Add responsive design for mobile/desktop
- [ ] Implement progress indicators for questionnaire
- [ ] Add animations and transitions
- [ ] Create printable results page

### 📊 Phase 5: Results & Interpretation
- [ ] Implement stress level categorization (Low, Moderate, High, Very High)
- [ ] Add detailed interpretation of results
- [ ] Include recommendations based on stress levels
- [ ] Add comparison between different stress tests
- [ ] Create summary statistics

### 🚀 Phase 6: Deployment & Optimization
- [ ] Configure for Cloudflare Workers deployment
- [ ] Optimize for static hosting
- [ ] Add meta tags and SEO optimization
- [ ] Test performance and accessibility
- [ ] Create deployment documentation

### 🧪 Phase 7: Testing & Polish
- [ ] Test all questionnaire flows
- [ ] Validate scoring accuracy
- [ ] Test responsive design across devices
- [ ] Add error handling and edge cases
- [ ] Final UI polish and bug fixes

## Technical Specifications

### Technology Stack
- **Framework**: Astro (static site generator)
- **Styling**: Tailwind CSS
- **Deployment**: Cloudflare Workers
- **Type**: Pure client-side static app

### Key Features
- Two different stress assessment tools
- Real-time scoring and interpretation
- Responsive design
- No server-side dependencies
- Local storage for results persistence
- Printable results

### File Structure
```
stress-test-app/
├── src/
│   ├── pages/
│   │   ├── index.astro (home page)
│   │   ├── test.astro (questionnaire)
│   │   └── results.astro (results page)
│   ├── components/
│   │   ├── Layout.astro
│   │   ├── QuestionCard.astro
│   │   ├── ProgressBar.astro
│   │   └── ResultsCard.astro
│   ├── data/
│   │   ├── dartmouth-questions.js
│   │   └── holmes-rahe-questions.js
│   └── styles/
│       └── global.css
├── public/
└── astro.config.mjs
```

## Stress Test Data Sources

### Dartmouth EAP Life Changes Stress Test
- 43 life events with stress point values
- Covers personal, work, family, and social changes
- Scoring: 0-100 (Low), 101-200 (Moderate), 201-300 (High), 300+ (Very High)

### Holmes-Rahe Stress Inventory
- 43 life events with Life Change Units (LCU)
- Original research-based stress assessment
- Scoring: 0-150 (Low), 151-300 (Moderate), 300+ (High)

## Next Steps
1. Create the main layout and home page
2. Implement the questionnaire components
3. Add the stress test data and scoring logic
4. Build the results page with interpretation
5. Style with Tailwind CSS for modern UI
6. Test and deploy to Cloudflare Workers