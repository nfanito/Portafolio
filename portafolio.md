# Instructions for Claude Code: Portfolio Website Development

## 1. Project Overview & Role Identity
[cite_start]You are building a high-end, minimalistic portfolio for a **Mid-Level UX Content Strategist and Product Designer**[cite: 18]. The portfolio must reflect a deep understanding of complex systems (finance/insurance), digital accessibility (WCAG), and AI-driven workflows. 

The tone of the portfolio should prioritize a **passion for challenges and a highly personal, driven narrative** over standard corporate descriptions.

### Core Tech Stack
* **Framework:** Next.js (App Router) or Astro (for maximum performance and SEO).
* **Styling:** Tailwind CSS (Custom thematic configuration).
* **Animations:** Framer Motion (Subtle, purposeful micro-interactions).
* **Hosting:** Vercel / Netlify.

---

## 2. Design Tokens & Visual Guide
* **Theme:** Light/Dark mode support (Defaulting to a sophisticated dark mode inspired by banking/fintech apps).
* **Colors:** * Primary/Background: Deep slate/charcoal (`#121214`).
    * Accent: Vibrant Wine/Crimson (`#A31D1D`) — inspired by the Banco Azteca branding in the case study.
    * Text: High-contrast crisp white and muted silver for secondary text.
* **Typography:** Sans-serif clean typeface (e.g., Inter, Geist, or Plus Jakarta Sans) to maintain conversational clarity.

---

## 3. Architecture & Page Structure

### 3.1 Hero Section
* **Headline:** Focus on impact and the personal drive for solving complex problems. 
    * *Draft Concept:* "Designing conversations, engineering clarity. I build seamless interactions for complex digital ecosystems."
* **Sub-headline:** Emphasize the +3 years of experience in finance and insurance, bridging UX writing and product design.

### 3.2 Featured Case Study: "Turnador en WhatsApp — Banco Azteca"
This section must be structured dynamically using the data from the reference document.

#### **Metadata Table:**
| Metric/Detail | Value |
| :--- | :--- |
| **Role** | [cite_start]Lead UX Content Strategist [cite: 18] |
| **Scale** | [cite_start]Digitalization for +3M daily users [cite: 19, 20] |
| **Focus** | [cite_start]Conversational Interaction Design, Information Architecture, End-to-End Content Strategy [cite: 36] |
| **Stack/Partners** | [cite_start]WhatsApp APIs via Yalo [cite: 40] |

#### **The Challenge & Objectives:**
* [cite_start]Massive digitalization of brick-and-mortar branch customers via QR code scanning[cite: 31].
* [cite_start]Reducing friction in physical queues and offloading operational stress from branch advisors[cite: 32, 33].
* [cite_start]**Critical User Insight:** Research revealed technology distrust in users aged 40+, combined with a high willingness to answer non-intrusive questions if it guarantees personalized, faster service[cite: 45, 48, 54].

#### **Strategic Execution (The 3 Key Decisions):**
1.  [cite_start]**Formal-Cercano Tone:** Shifting from rigid automation to human-centered phrasing to build trust among older demographics[cite: 59, 62].
2.  [cite_start]**Agile 3-Question Profiler:** Eliminating intrusive friction points (like asking for monthly income) to boost completion rates without causing user fatigue[cite: 68, 69].
3.  [cite_start]**Contextual App Migration:** Educating users about self-service features on the primary mobile app during their digital wait time, optimizing long-term branch traffic[cite: 70, 71].

#### **Validation & Impact (A/B Testing Display):**
[cite_start]Create a component that compares the formal vs. conversational copy iterations[cite: 100, 103]:
* [cite_start]*Formal (A):* "Bienvenido al sistema de asignación de turnos. Indique su tipo de trámite." [cite: 103]
* [cite_start]*Formal-Cercano (B):* "Te damos la bienvenida a la sucursal. ¿En qué te podemos ayudar hoy?" [cite: 103]
* [cite_start]**Result Component:** Highlight a prominent **+90% increase in effectiveness** for the humanized copy during field validation[cite: 104].

#### **Deliverables Showcased:**
* [cite_start]Living Tone & Voice Manual (with active glosaries and forbidden words frameworks)[cite: 91, 92, 151, 152].
* [cite_start]Conversational QA guidelines and fully annotated high-fidelity interaction prototypes[cite: 153, 155, 156].

---

## 4. Code Implementation Guidelines for Claude

### Step 1: Initialize the UI Components
* Build a reusable `Case Study Card` component that utilizes a clean grid layout.
* [cite_start]Create an interactive `Before/After` or `A/B Copy Comparison` toggle to beautifully showcase UX writing transformations[cite: 103].

### Step 2: Accessibility (WCAG Compliance)
* Ensure all text combinations meet **WCAG AAA contrast ratios**.
* Implement explicit `aria-labels` for all interactive chat-bot mockups or prototype links included in the portfolio.
* Keyboard navigation must be fully supported across the project grid.

### Step 3: Performance Check
* Optimize any embedded workspace/mobile screens (like the WhatsApp interface mockups) using Next.js `Image` components or Astro's picture optimization tools to keep loading speeds under 1.2s.

---

## 5. Deployment Commands
Once the structure is generated, execute:
```bash
npm run build
# Ensure zero linter or typescript errors before staging for deployment.