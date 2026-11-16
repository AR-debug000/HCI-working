# Usability Evaluation Report: Pakistan Railways Website

* **Target Platform:** Pakistan Railways Official Website ([pakrail.gov.pk](https://www.pakrail.gov.pk))
* **Evaluator / Course:** HCI & User Experience Workflow - Week 1 Assignment
* **Date:** November 16, 2026

---

## 1. Executive Summary
This report identifies key user experience (UX) and interface design flaws on the Pakistan Railways official website. The objective of this evaluation is to analyze navigation friction, visual clutter, error handling limitations, and information architecture bottlenecks that impact everyday commuters attempting to check train timings, schedules, or ticketing information.

---

## 2. Identified Usability Flaws (Pain Points)

### A. Visual Clutter and Information Overload on the Homepage
* **The Problem:** The landing page crams a vast amount of disparate information into a single view—including leadership profiles, notices, tenders, video galleries, and multiple scrolling banners.
* **Why it’s a Flaw (Heuristic Violation):** Violates Jakob's Law and the principle of *Aesthetic and Minimalist Design*. Users looking for core tasks (like booking a ticket or checking timings) are overwhelmed by administrative announcements and ministerial messages right at the top.
* **Proposed Fix:** Declutter the homepage by prioritizing primary user actions (Search Train, Check Timings, E-Ticket) in a prominent "Hero Section," relegating tenders, news, and official profiles to secondary sub-pages.

### B. Confusing Navigation & Fragmented Ticketing Path
* **The Problem:** The links for critical actions (such as "RABTA", "E-Ticket", and "Train Timings") are scattered across the top navigation bar and footer without a clear hierarchy. 
* **Why it’s a Flaw (Heuristic Violation):** Violates *Consistency and Standards*. Users expect a standardized booking workflow (similar to modern e-commerce or airline apps). Instead, the redirection to booking portals feels abrupt and disconnected from the main institutional site.
* **Proposed Fix:** Implement a unified global navigation header featuring a clear, persistent Call-to-Action (CTA) button labeled **"Book Ticket"** that seamlessly guides the user.

### C. Poor Mobile Responsiveness & Layout Scaling
* **The Problem:** While the site adapts to smaller screens, certain text blocks, tables (like Fares and Rates tables), and administrative galleries break alignment or require excessive horizontal scrolling on mobile viewports.
* **Why it’s a Flaw (Heuristic Violation):** Violates *Flexibility and Efficiency of Use*. A vast majority of users access transport portals via mobile devices; horizontal scrolling for core text creates severe friction.
* **Proposed Fix:** Redesign data-heavy tables into responsive card layouts for mobile viewports, ensuring all text wraps cleanly within the screen boundaries.

### D. Lack of Instant Feedback and Error Prevention
* **The Problem:** Interactive sections and search queries lack real-time visual feedback (such as skeleton loaders, instant validation states, or clear spinners) when a request is processing.
* **Why it’s a Flaw (Heuristic Violation):** Violates *Visibility of System Status*. When a user clicks a query button, the lack of immediate feedback makes them feel the page has frozen, often leading to repeated accidental multi-clicks.
* **Proposed Fix:** Add micro-interactions, explicit loading spinners, and inline form validation to assure users that their actions are being processed by the system.

---

## 3. Visual Evidence & Screenshots
*(Place your captured screenshots inside the `images/` folder and reference them here)*

* **Homepage Clutter & Overload:**
  ```markdown
  ![Homepage Clutter](../images/homepage-clutter.png)