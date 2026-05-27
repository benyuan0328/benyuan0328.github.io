# Structure Adjustment Log

Date: 2026-05-27

## Scope

This log records the first architecture adjustment for version 2. Only the navigation, section order, section IDs, section titles, and the removed Expertise area were changed.

## Changes

### 1. Navbar

Updated the navigation labels and anchor links to the requested English order:

```html
<a class="nav-tab active" href="#about">About</a>
<a class="nav-tab" href="#skills">Skills</a>
<a class="nav-tab" href="#projects">Projects</a>
<a class="nav-tab" href="#experience">Experience</a>
<a class="nav-tab" href="#contact">Contact</a>
```

### 2. Section IDs and Order

Reordered the page structure to:

```html
<div class="hero" id="about">
<div class="section" id="skills">
<div class="section" id="projects">
<div class="section" id="experience">
<div class="section" id="contact">
```

### 3. Section Titles

Changed visible section titles from Chinese to English:

```html
<div class="section-title">Skills</div>
<div class="section-title">Projects</div>
<div class="section-title">Experience</div>
<div class="section-title">Contact</div>
```

### 4. Projects Naming

Renamed the portfolio section from `作品集` to `Projects`.

### 5. Expertise Section Removed

Removed the full `id="expertise"` section from the page.

Also removed the unused Expertise CSS:

```css
.expertise-grid
.expertise-item
.expertise-img
.expertise-body
.expertise-title
.expertise-desc
```

### 6. Contact Anchor

Added a clear `Contact` section so the Navbar `#contact` link has a matching target.

```html
<div class="section" id="contact">
  <div class="section-title">Contact</div>
```

## Not Changed

- No rewrite of Skills content yet.
- No redesign of visual style, colors, typography, or spacing.
- No changes to project descriptions, work experience content, or personal bio.

## Follow-up Fixes

### 2026-05-27 Navbar About Anchor

Added `scroll-margin-top` to the `About` hero section so clicking the Navbar `About` link keeps the full profile photo and intro visible below the sticky Navbar.

```css
.hero {
  scroll-margin-top: 88px;
}
```

Added a mobile-specific value to match the smaller mobile content padding:

```css
.hero {
  scroll-margin-top: 72px;
}
```

### 2026-05-27 Contact Divider

Removed the extra divider line from `.footer-msg` and kept only the `Contact` section divider under the title.

```css
.footer-msg {
  margin-top: 3rem;
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
}
```

### 2026-05-27 Navbar Active State

Added a small vanilla JavaScript controller so the Navbar underline moves to the active section when a nav item is clicked or when the page scrolls into another section.

```js
const navTabs = document.querySelectorAll(".nav-tab");
const sections = document.querySelectorAll("#about, #skills, #projects, #experience, #contact");

function setActiveNav(id) {
  navTabs.forEach((tab) => {
    tab.classList.toggle("active", tab.getAttribute("href") === `#${id}`);
  });
}
```

### 2026-05-27 Section Anchor Offset

Added `scroll-margin-top` to standard sections so clicking `Skills`, `Projects`, `Experience`, or `Contact` lands with the section title visible under the sticky Navbar.

```css
.section {
  scroll-margin-top: 88px;
}
```

Added a mobile-specific value:

```css
.section {
  scroll-margin-top: 72px;
}
```

### 2026-05-27 Skills UI and Copy Draft

Reworked the Skills section from keyword-only bullets into value-oriented capability descriptions.

Updated the layout from an inline grid style to a reusable `.skills-grid` class:

```html
<div class="skills-grid">
```

Added a two-level category header pattern:

```html
<div class="skills-block-title">AI 應用與自動化</div>
<div class="skills-block-subtitle">AI & Automation</div>
```

Updated each bullet to follow the requested pattern: skill noun, action/application context, and business value.

```html
<li><strong>流程自動化：</strong>熟練運用 n8n 設計自動化 Workflow，能跨平台串接 API 以取代人工重複性作業，提升營運效率。</li>
```

Added Skills-specific CSS for readable dense resume content:

```css
.skills-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem 3rem;
}

.skills-block-subtitle {
  font-size: 12px;
  color: var(--text-light);
  margin-bottom: 0.85rem;
}

.skills-list strong {
  color: #2b5c4d;
  font-weight: 700;
}
```

### 2026-05-27 Skills Card Layout

Changed the Skills section from a two-column text matrix to a vertical `1 x 4` card layout.

Each card now follows this structure:

```html
<div class="skills-card">
  <div class="skills-card-header">
    <div class="skills-card-icon" aria-hidden="true">...</div>
    <div>
      <div class="skills-card-title">AI 應用與自動化</div>
      <div class="skills-card-subtitle">AI & Automation</div>
    </div>
  </div>
  <ul class="skills-list">...</ul>
  <div class="skill-tags">...</div>
</div>
```

Added card styling to create clearer grouping while staying close to the existing resume visual system:

```css
.skills-card {
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1.4rem 1.6rem;
  background: #ffffff;
}
```

Added tag styling for quickly scannable skill keywords:

```css
.skill-tag {
  font-size: 13px;
  line-height: 1.4;
  padding: 0.08rem 0.55rem;
  border: 1px solid rgba(76, 175, 150, 0.45);
  border-radius: 999px;
  background: rgba(76, 175, 150, 0.08);
  color: #2b5c4d;
}
```

Preserved the full long-form Skills copy from the previous draft.

### 2026-05-27 Skills Card Text Alignment

Removed the fixed two-column bullet layout that created excessive spacing between the skill label and description.

Before:

```css
.skills-list li {
  display: grid;
  grid-template-columns: 112px 1fr;
  gap: 0.9rem;
}
```

After:

```css
.skills-list li {
  position: relative;
  padding-left: 0.95rem;
}
```

Merged the English subtitle into the main card title line:

```html
<div class="skills-card-title">AI 應用與自動化 <span class="skills-title-en">（AI & Automation）</span></div>
```

### 2026-05-27 Projects Card Layout and Copy Draft

Reworked the Projects section from a two-column compact portfolio grid into a vertical `1 x 4` project card layout.

The project order now starts with the enterprise AI/security project:

```text
企業級 PII 個資保護與還原引擎
Line Bot 智能對話記帳系統
孫燕姿《天黑黑》音樂導覽一頁式網站 (AI 敏捷開發)
PetGo｜寵物友善空間自媒體
```

Each card now follows this structure:

```html
<div class="project-item">
  <div class="project-img">...</div>
  <div class="project-body">
    <div class="project-title">...</div>
    <ul class="project-points">...</ul>
    <div class="project-tags">...</div>
    <div class="project-links">...</div>
  </div>
</div>
```

Updated the copy logic to follow:

```text
Business pain point / project overview -> technical solution -> architecture or operations -> project outcome
```

Added project card styling:

```css
.project-item {
  display: flex;
  gap: 1.4rem;
  align-items: flex-start;
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1.35rem;
  background: #ffffff;
}
```

Added project-specific tags:

```css
.project-tag {
  font-size: 13px;
  line-height: 1.4;
  padding: 0.08rem 0.55rem;
  border: 1px solid rgba(76, 175, 150, 0.45);
  border-radius: 999px;
  background: rgba(76, 175, 150, 0.08);
  color: #2b5c4d;
}
```

Kept project links at the bottom of each card so the reader can scan value and results before opening external proof links.

### 2026-05-27 Skills Differentiated Summary Layout

Changed the Skills section away from the same long-card structure used in Projects.

Skills now uses a `2 x 2` summary-card layout inspired by the earlier Expertise section:

```html
<div class="skills-card">
  <div class="skills-card-icon" aria-hidden="true">...</div>
  <div class="skills-card-body">
    <div class="skills-card-title">AI 應用與自動化 <span class="skills-title-en">（AI & Automation）</span></div>
    <div class="skills-summary">...</div>
  </div>
</div>
```

Removed the long bullet lists and tag rows from Skills so the section works as a concise capability overview, while Projects keeps the deeper project narrative.

### 2026-05-27 Projects Outer Border Removal

Removed the outer border from each project card to reduce repeated card framing between Skills and Projects.

```css
.project-item {
  display: flex;
  gap: 1.4rem;
  align-items: flex-start;
  padding: 0.6rem 0 1.25rem;
  background: transparent;
}
```

The project image border remains as a visual anchor, and the long-form project content remains unchanged.

### 2026-05-27 Skills Hover Interaction

Added a hover animation to the Skills summary cards, based on the earlier Expertise interaction style.

```css
.skills-card:hover {
  transform: translateY(-4px);
  border-color: rgba(76, 175, 150, 0.35);
  box-shadow: 0 12px 24px rgba(76, 175, 150, 0.08);
}

.skills-card:hover .skills-card-icon {
  background: var(--green);
  color: #ffffff;
}
```

The animation keeps the section lightweight while making each capability block feel more interactive and easier to focus on.

### 2026-05-27 Skills Border and Highlight Refinement

Softened the Skills card border so the cards feel lighter:

```css
.skills-card {
  border: 1px solid rgba(224, 224, 224, 0.65);
}
```

Added selective highlights to the Skills summaries for interviewer scanning. Highlighted keywords focus on technical proof, implementation capability, and business value, including:

```text
Prompt Engineering
Gemini / LLM API 串接
高容錯率與防幻覺機制
n8n 自動化 Workflow
Vibe Coding 實戰經驗
Docker / Docker Compose
Instagram Reels 短影音演算法
Google Analytics (GA)
Meta 廣告投放
CTR 與 CPC
高保真 Wireframe
工程團隊與商業端之間的橋樑
```

Also cleaned up stray HTML in the first Skills summary.

### 2026-05-27 Navbar Scroll Active Timing

Replaced the previous `IntersectionObserver` active-state logic with a scroll-position based section detector.

The active Navbar item now updates when the section passes a line just below the sticky Navbar, so scrolling into Skills immediately moves the underline from `About` to `Skills`.

```js
function updateActiveNavOnScroll() {
  const navHeight = document.querySelector("nav").offsetHeight;
  const activationLine = window.scrollY + navHeight + 96;
  let activeId = sections[0].id;

  sections.forEach((section) => {
    if (section.offsetTop <= activationLine) {
      activeId = section.id;
    }
  });

  setActiveNav(activeId);
}
```

Added `requestAnimationFrame` throttling for smoother scroll performance.

### 2026-05-27 Experience Section Split

Split the Experience section into three subsections:

```text
Work Experience
Education & Training
Certification
```

Moved `Cloud Solution Architect 培訓班 • 台科大 • 2025.11 - 2026.06` from Work Experience into Education & Training.

Added National Taipei University education copy:

```text
國立臺北大學｜數位行銷學系學士（畢業）
商業管理與行銷底蘊
跨領域優勢整合
```

Added certification cards:

```html
<div class="cert-item">
  <div class="cert-title">Microsoft AI-900</div>
  <div class="cert-meta">Azure AI Fundamentals</div>
</div>
```

Created lightweight CSS for subsections and certifications:

```css
.exp-subsection-title {
  font-size: 15px;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 1.25rem;
  padding-bottom: 0.45rem;
  border-bottom: 1px solid rgba(224, 224, 224, 0.7);
}

.cert-item {
  border: 1px solid rgba(76, 175, 150, 0.35);
  border-radius: 8px;
  padding: 0.75rem 1rem;
  background: rgba(76, 175, 150, 0.06);
}
```

### 2026-05-27 Experience Indented Subsection Labels

Added the National Taipei University date:

```html
<span class="exp-date">2020.09 - 2025.12</span>
```

Refined the three Experience subsection labels into an indented reading structure with a subtle left guide line and small pill labels.

```css
.exp-subsection {
  position: relative;
  margin-bottom: 2.75rem;
  padding-left: 1.25rem;
  border-left: 2px solid rgba(76, 175, 150, 0.16);
}

.exp-subsection-title {
  display: inline-flex;
  align-items: center;
  font-size: 13px;
  font-weight: 700;
  color: #2b5c4d;
  padding: 0.18rem 0.65rem;
  border: 1px solid rgba(76, 175, 150, 0.28);
  border-radius: 999px;
  background: rgba(76, 175, 150, 0.06);
}
```

### 2026-05-27 Experience Subsection Content Indent

Added a shared content wrapper so the content under `Work Experience`, `Education & Training`, and `Certification` is indented consistently.

```css
.exp-subsection-content {
  padding-left: 1.25rem;
}
```

Wrapped each subsection body:

```html
<div class="exp-subsection">
  <div class="exp-subsection-title">Work Experience</div>
  <div class="exp-subsection-content">
    ...
  </div>
</div>
```

### 2026-05-27 Projects and Skills Order Swap

Swapped the page order from:

```text
About -> Skills -> Projects -> Experience -> Contact
```

to:

```text
About -> Projects -> Skills -> Experience -> Contact
```

Updated the Navbar order to match:

```html
<a class="nav-tab active" href="#about">About</a>
<a class="nav-tab" href="#projects">Projects</a>
<a class="nav-tab" href="#skills">Skills</a>
<a class="nav-tab" href="#experience">Experience</a>
<a class="nav-tab" href="#contact">Contact</a>
```

Updated the scroll active-state section order:

```js
const sections = document.querySelectorAll("#about, #projects, #skills, #experience, #contact");
```

### 2026-05-27 About Positioning Statement and Highlights

Added a positioning statement under the name:

```html
<div class="hero-position">AI 應用開發 × 商業需求整合</div>
```

Reworked the About copy into two paragraphs:

```text
1. Commercial background -> AI implementation capability -> deployed project proof
2. Business-to-technical translation -> desired AI development team role
```

Added highlights for interviewer scanning:

```text
商業需求分析
AI 系統落地部署
PII 個資保護引擎（100% 屏蔽率）
Line Bot 智能記帳系統（24/7 運行、月成本 $0）
```

Added CSS for the positioning line and paragraph spacing:

```css
.hero-position {
  font-size: 15px;
  font-weight: 700;
  color: var(--green);
  margin-bottom: 1rem;
  line-height: 1.5;
}
```

### 2026-05-27 Navbar Brand Link

Updated the Navbar to include the name on the left for visual balance and standard site navigation behavior.

```html
<a class="nav-brand" href="#about">袁從晉 Ben</a>
<div class="nav-links">
  <a class="nav-tab active" href="#about">About</a>
  <a class="nav-tab" href="#projects">Projects</a>
  <a class="nav-tab" href="#skills">Skills</a>
  <a class="nav-tab" href="#experience">Experience</a>
  <a class="nav-tab" href="#contact">Contact</a>
</div>
```

The brand link returns users to the top/About section, while active underline behavior remains scoped to `.nav-tab` links only.

### 2026-05-27 Navbar Brand Visual Weight

Adjusted the left-side Navbar name to read as a stable brand anchor instead of another green navigation link.

```css
.nav-brand {
  font-size: 15px;
  font-weight: 800;
  color: #222222;
}

.nav-brand:hover {
  color: #222222;
}
```

Right-side navigation links remain green, creating clearer left/right responsibility: identity on the left, navigation on the right.

### 2026-05-27 Final Code Review Fixes

Added `rel="noopener noreferrer"` to external links that open in a new tab.

```html
target="_blank" rel="noopener noreferrer"
```

Improved mobile Navbar behavior by allowing the right-side nav links to scroll horizontally while keeping the left-side name visible.

```css
.nav-links {
  overflow-x: auto;
  scrollbar-width: none;
}
```

Updated the hero image comment to match the current `scale(1.0)` behavior.

### 2026-05-27 Company-Specific Version Template

Created a `versions/` directory for future company-specific portfolio pages while keeping `index.html` as the general public version.

```text
index.html
versions/company-template.html
```

Copied the current general version into `versions/company-template.html` as the base template for future customized applications.

Because the template lives one folder deeper than `index.html`, updated local image paths inside the template to reference assets from the project root.

```html
<img src="../photo.jpg" alt="袁從晉 Ben">
<img src="../Secure-PII-photo.jpg" class="pii-img" alt="企業級 PII 個資保護與還原引擎">
<img src="../Linebot-photo.png" class="linebot-img" alt="Line Bot 智能對話記帳系統">
<img src="../YanZi-wikipedia.jpg" class="yanzi-img" alt="孫燕姿音樂導覽">
<img src="../PetGo-Logo.jpg" class="petgo-logo-img" alt="PetGo Logo">
```

This keeps the main site stable while allowing future URLs such as:

```text
https://benyuan0328.github.io/versions/company-template.html
```

### 2026-05-27 PHISON Custom Version Page

Created the first company-specific portfolio page for PHISON.

```text
versions/phison.html
```

The page was copied from `versions/company-template.html` so it keeps the current general layout and root-relative asset fixes for nested pages.

Updated the browser title to identify the page as the PHISON customized resume version.

```html
<title>Ben | PHISON 客製履歷</title>
```

Public URL after GitHub Pages deployment:

```text
https://benyuan0328.github.io/versions/phison.html
```

### 2026-05-27 Asset Directory Cleanup

Reorganized website image assets into a dedicated folder so the root directory stays focused on entry pages and project metadata.

```text
assets/images/profile.jpg
assets/images/project-pii.jpg
assets/images/project-linebot.png
assets/images/project-yanzi.jpg
assets/images/project-petgo.jpg
```

Renamed image files to describe their role instead of their source filename.

```text
photo.jpg -> assets/images/profile.jpg
Secure-PII-photo.jpg -> assets/images/project-pii.jpg
Linebot-photo.png -> assets/images/project-linebot.png
YanZi-wikipedia.jpg -> assets/images/project-yanzi.jpg
PetGo-Logo.jpg -> assets/images/project-petgo.jpg
```

Updated image paths across the general page and versioned pages.

```html
<!-- index.html -->
<img src="assets/images/profile.jpg" alt="袁從晉 Ben">

<!-- versions/*.html -->
<img src="../assets/images/profile.jpg" alt="袁從晉 Ben">
```

Updated `.gitignore` to keep local editor, virtual environment, and private PDF files out of Git by default.
