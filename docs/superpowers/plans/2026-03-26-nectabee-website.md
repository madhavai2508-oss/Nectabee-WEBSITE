# NectaBee Premium Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a premium, story-driven single-page scrolling website for NectaBee honey brand using Next.js 16.2, Tailwind CSS v4, and shadcn/ui.

**Architecture:** Next.js App Router with a single-page homepage composed of 17 section components in strict wireframe order. Client Components for interactive sections (header, forms, FAQ accordion, scroll animations). Server Components where possible. No backend — forms use mailto fallback. Images use Next.js `<Image>` with placeholder assets.

**Tech Stack:** Next.js 16.2, React 19, Tailwind CSS v4.2, shadcn/ui (Tailwind v4 mode), Lucide React, Framer Motion, React Hook Form + Zod, next/font (Playfair Display + Inter)

---

## File Structure

```
nectabee/
├── app/
│   ├── layout.tsx              # Root layout: fonts, metadata, global providers
│   ├── page.tsx                # Homepage: assembles all 17 sections
│   ├── globals.css             # Tailwind v4 imports + @theme design tokens
│   └── favicon.ico
├── components/
│   ├── ui/                     # shadcn/ui components (accordion, button, input, etc.)
│   ├── sections/
│   │   ├── Header.tsx          # Sticky header with blur-on-scroll
│   │   ├── Hero.tsx            # Two-column hero
│   │   ├── StorySection.tsx    # "I am NectaBee" emotional entry
│   │   ├── ProblemSection.tsx  # Why the system needed change
│   │   ├── SolutionSection.tsx # 4 solution cards
│   │   ├── AuthoritySection.tsx# 2 large + 4 small leader cards
│   │   ├── JourneySection.tsx  # 6-step hive-to-home flow
│   │   ├── ApiarySection.tsx   # Full-width image with overlay
│   │   ├── ProductSection.tsx  # 4 product cards
│   │   ├── WhySection.tsx      # 4 pillar cards
│   │   ├── GiftingSection.tsx  # Split layout: image + content
│   │   ├── B2BSection.tsx      # B2B supply section
│   │   ├── BeeEthicsSection.tsx# Hexagon grid layout
│   │   ├── TraceabilitySection.tsx # Flow: Apiary to Jar
│   │   ├── FAQSection.tsx      # Accordion
│   │   ├── ContactSection.tsx  # Split: info + form
│   │   └── Footer.tsx          # Minimal footer
│   ├── ScrollReveal.tsx        # Framer Motion scroll animation wrapper
│   └── SmoothScroll.tsx        # Smooth scroll handler for anchor links
├── lib/
│   └── utils.ts                # cn() utility from shadcn
├── public/
│   ├── images/
│   │   ├── hero-honey.png      # Hero bottle image
│   │   ├── bee-mascot.png      # Bee mascot for story section
│   │   ├── apiary-landscape.jpg# Apiary drone shot
│   │   ├── gift-box.jpg        # Luxury gift box
│   │   ├── honey-tulsi.jpg     # Tulsi honey product
│   │   ├── honey-acacia.jpg    # Acacia honey product
│   │   ├── honey-vitex.jpg     # Vitex honey product
│   │   └── honey-mustard.jpg   # Mustard honey product
│   ├── placeholder.svg         # Generic placeholder for missing images
│   └── robots.txt
├── components.json             # shadcn/ui config
├── next.config.ts              # Next.js config
├── postcss.config.mjs          # PostCSS with @tailwindcss/postcss
├── tsconfig.json               # TypeScript config
├── package.json
└── .gitignore
```

---

## Task 1: Project Scaffolding

**Files:**
- Create: `nectabee/` (entire project via create-next-app)
- Modify: `nectabee/package.json` (add dependencies)
- Modify: `nectabee/postcss.config.mjs`

- [ ] **Step 1: Create Next.js project**

```bash
cd "D:/Nectabee WEBSITE"
npx create-next-app@latest nectabee --typescript --tailwind --eslint --app --src-dir=false --import-alias="@/*" --turbopack
```

When prompted for defaults, accept them (TypeScript, Tailwind, ESLint, App Router, Turbopack).

- [ ] **Step 2: Install additional dependencies**

```bash
cd "D:/Nectabee WEBSITE/nectabee"
npm install framer-motion react-hook-form @hookform/resolvers zod lucide-react
```

- [ ] **Step 3: Verify project runs**

```bash
cd "D:/Nectabee WEBSITE/nectabee"
npm run dev
```

Expected: Dev server starts on http://localhost:3000 with default Next.js page.

- [ ] **Step 4: Commit**

```bash
cd "D:/Nectabee WEBSITE/nectabee"
git init
git add -A
git commit -m "chore: scaffold Next.js 16.2 project with Tailwind v4"
```

---

## Task 2: Initialize shadcn/ui

**Files:**
- Create: `nectabee/components.json`
- Create: `nectabee/lib/utils.ts`
- Modify: `nectabee/app/globals.css`

- [ ] **Step 1: Run shadcn init**

```bash
cd "D:/Nectabee WEBSITE/nectabee"
npx shadcn@latest init
```

Select: New York style, Tailwind CSS v4, default colors. This creates `components.json`, `lib/utils.ts`, and updates `globals.css`.

- [ ] **Step 2: Install required shadcn components**

```bash
cd "D:/Nectabee WEBSITE/nectabee"
npx shadcn@latest add accordion button input textarea
```

- [ ] **Step 3: Verify shadcn components exist**

```bash
ls "D:/Nectabee WEBSITE/nectabee/components/ui/"
```

Expected: `accordion.tsx`, `button.tsx`, `input.tsx`, `textarea.tsx` files exist.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "chore: initialize shadcn/ui with accordion, button, input, textarea"
```

---

## Task 3: Design System — Fonts, Colors, Tokens

**Files:**
- Modify: `nectabee/app/globals.css` (Tailwind v4 @theme tokens)
- Modify: `nectabee/app/layout.tsx` (fonts + metadata)

- [ ] **Step 1: Configure globals.css with NectaBee design tokens**

Replace the contents of `nectabee/app/globals.css` with:

```css
@import "tailwindcss";
@import "tw-animate-css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  /* === NectaBee Color Palette === */
  --color-cream: #FBFAF7;
  --color-cream-dark: #F5F0E8;
  --color-gold: #C9A24C;
  --color-gold-deep: #B98F34;
  --color-gold-light: #D4B86A;
  --color-gold-shimmer: #DBCA7A;
  --color-ink: #1B1B1B;
  --color-muted: #6B6B6B;
  --color-border: rgba(27, 27, 27, 0.10);
  --color-white: #FFFFFF;

  /* === Semantic Colors === */
  --color-background: #FBFAF7;
  --color-foreground: #1B1B1B;
  --color-primary: #C9A24C;
  --color-primary-foreground: #FBFAF7;
  --color-secondary: #F5F0E8;
  --color-secondary-foreground: #1B1B1B;
  --color-card: #FFFFFF;
  --color-card-foreground: #1B1B1B;
  --color-muted-foreground: #6B6B6B;
  --color-destructive: #EF4444;

  /* === Border Radius === */
  --radius-sm: 0.75rem;
  --radius-md: 1.125rem;
  --radius-lg: 1.5rem;
  --radius-xl: 1.75rem;
  --radius-full: 9999px;

  /* === Shadows === */
  --shadow-card: 0 4px 24px -4px rgba(0, 0, 0, 0.06);
  --shadow-gold: 0 4px 20px -4px rgba(201, 162, 76, 0.3);
  --shadow-premium: 0 8px 32px -8px rgba(201, 162, 76, 0.2);

  /* === Fonts === */
  --font-heading: var(--font-playfair), "Georgia", serif;
  --font-body: var(--font-inter), "Inter", system-ui, sans-serif;

  /* === Container === */
  --container-max-width: 1120px;

  /* === Animations === */
  --animate-float: float 4s ease-in-out infinite;

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-12px); }
  }
}

/* === Utility Classes === */
.text-gradient-gold {
  background: linear-gradient(135deg, var(--color-gold), var(--color-gold-light));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.bg-gradient-gold {
  background: linear-gradient(135deg, var(--color-gold), var(--color-gold-deep));
}

/* === Base Styles === */
body {
  font-family: var(--font-body);
  background-color: var(--color-background);
  color: var(--color-foreground);
  line-height: 1.45;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

h1, h2, h3, h4, h5, h6 {
  font-family: var(--font-heading);
}
```

- [ ] **Step 2: Configure layout.tsx with fonts and metadata**

Replace `nectabee/app/layout.tsx` with:

```tsx
import type { Metadata } from "next";
import { Playfair_Display, Inter } from "next/font/google";
import "./globals.css";

const playfair = Playfair_Display({
  subsets: ["latin"],
  variable: "--font-playfair",
  display: "swap",
  weight: ["400", "500", "600", "700"],
});

const inter = Inter({
  subsets: ["latin"],
  variable: "--font-inter",
  display: "swap",
  weight: ["300", "400", "500", "600", "700"],
});

export const metadata: Metadata = {
  title: "NectaBee | Honey. Refined by Nature.",
  description:
    "Premium infused honey crafted with real botanicals, bee-first ethics, and gentle processing. Gift-worthy. Export-ready. Modern luxury wellness.",
  keywords: [
    "premium honey",
    "infused honey",
    "ethical honey",
    "gifting honey",
    "export honey",
    "real botanicals",
    "bee-first",
  ],
  openGraph: {
    title: "NectaBee | Honey. Refined by Nature.",
    description:
      "Premium infused honey crafted with real botanicals, bee-first ethics, and gentle processing.",
    type: "website",
    url: "https://nectabee.com",
    siteName: "NectaBee",
  },
  twitter: {
    card: "summary_large_image",
    title: "NectaBee | Honey. Refined by Nature.",
    description:
      "Premium infused honey crafted with real botanicals, bee-first ethics, and gentle processing.",
  },
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" className={`${playfair.variable} ${inter.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

- [ ] **Step 3: Verify fonts load correctly**

```bash
npm run dev
```

Open http://localhost:3000 — check that the page uses Inter for body text and page loads without errors. Check browser devtools that `--font-playfair` and `--font-inter` CSS variables are set on `<html>`.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "feat: configure NectaBee design system (colors, fonts, tokens)"
```

---

## Task 4: ScrollReveal Component + Placeholder Image

**Files:**
- Create: `nectabee/components/ScrollReveal.tsx`
- Create: `nectabee/public/images/placeholder.svg`

- [ ] **Step 1: Create ScrollReveal wrapper using Framer Motion**

Create `nectabee/components/ScrollReveal.tsx`:

```tsx
"use client";

import { motion } from "framer-motion";
import { ReactNode } from "react";

interface ScrollRevealProps {
  children: ReactNode;
  className?: string;
  delay?: number;
}

export default function ScrollReveal({
  children,
  className = "",
  delay = 0,
}: ScrollRevealProps) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 30 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: "-100px" }}
      transition={{ duration: 0.7, delay, ease: "easeOut" }}
      className={className}
    >
      {children}
    </motion.div>
  );
}
```

- [ ] **Step 2: Create placeholder SVG for missing images**

Create `nectabee/public/images/placeholder.svg`:

```svg
<svg width="800" height="600" viewBox="0 0 800 600" fill="none" xmlns="http://www.w3.org/2000/svg">
  <rect width="800" height="600" fill="#F5F0E8"/>
  <text x="400" y="300" text-anchor="middle" dominant-baseline="middle" font-family="sans-serif" font-size="24" fill="#C9A24C">NectaBee</text>
</svg>
```

- [ ] **Step 3: Copy image assets from old codebase**

```bash
mkdir -p "D:/Nectabee WEBSITE/nectabee/public/images"
cp "D:/Nectabee WEBSITE/old demo codebase/src/assets/"* "D:/Nectabee WEBSITE/nectabee/public/images/"
```

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "feat: add ScrollReveal component and image assets"
```

---

## Task 5: Sticky Header

**Files:**
- Create: `nectabee/components/sections/Header.tsx`

- [ ] **Step 1: Create Header component**

Create `nectabee/components/sections/Header.tsx`:

```tsx
"use client";

import { useState, useEffect } from "react";
import { Menu, X } from "lucide-react";
import Link from "next/link";

const navLinks = [
  { label: "Home", href: "#home" },
  { label: "Story", href: "#story" },
  { label: "Honey", href: "#products" },
  { label: "Authority", href: "#authority" },
  { label: "Gifting", href: "#gifting" },
  { label: "Contact", href: "#contact" },
];

export default function Header() {
  const [scrolled, setScrolled] = useState(false);
  const [menuOpen, setMenuOpen] = useState(false);

  useEffect(() => {
    const onScroll = () => setScrolled(window.scrollY > 40);
    window.addEventListener("scroll", onScroll, { passive: true });
    return () => window.removeEventListener("scroll", onScroll);
  }, []);

  const handleNavClick = (e: React.MouseEvent<HTMLAnchorElement>, href: string) => {
    e.preventDefault();
    setMenuOpen(false);
    const id = href.replace("#", "");
    const el = document.getElementById(id);
    if (el) {
      const headerOffset = 80;
      const top = el.getBoundingClientRect().top + window.scrollY - headerOffset;
      window.scrollTo({ top, behavior: "smooth" });
    }
  };

  return (
    <header
      className={`fixed top-0 left-0 right-0 z-50 transition-all duration-500 ${
        scrolled
          ? "bg-[var(--color-background)]/80 backdrop-blur-lg shadow-[var(--shadow-card)]"
          : "bg-transparent"
      }`}
    >
      <div className="mx-auto flex max-w-[var(--container-max-width)] items-center justify-between px-4 py-4 lg:px-8">
        <Link href="/" className="font-[family-name:var(--font-heading)] text-2xl font-bold tracking-tight text-[var(--color-foreground)]">
          Necta<span className="text-[var(--color-primary)]">Bee</span>
        </Link>

        <nav className="hidden items-center gap-8 lg:flex">
          {navLinks.map((l) => (
            <a
              key={l.href}
              href={l.href}
              onClick={(e) => handleNavClick(e, l.href)}
              className="text-sm font-medium text-[var(--color-muted)] transition-colors hover:text-[var(--color-foreground)]"
            >
              {l.label}
            </a>
          ))}
        </nav>

        <div className="hidden items-center gap-3 lg:flex">
          <a
            href="#products"
            onClick={(e) => handleNavClick(e, "#products")}
            className="bg-gradient-gold rounded-lg px-5 py-2.5 text-sm font-medium text-[var(--color-primary-foreground)] shadow-[var(--shadow-gold)] transition-opacity hover:opacity-90"
          >
            Shop Now
          </a>
          <a
            href="#gifting"
            onClick={(e) => handleNavClick(e, "#gifting")}
            className="rounded-lg border border-[var(--color-border)] px-5 py-2.5 text-sm font-medium text-[var(--color-foreground)] transition-colors hover:bg-[var(--color-secondary)]"
          >
            Bulk Enquiry
          </a>
        </div>

        <button
          className="p-2 text-[var(--color-foreground)] lg:hidden"
          onClick={() => setMenuOpen(!menuOpen)}
          aria-label="Toggle menu"
        >
          {menuOpen ? <X size={24} /> : <Menu size={24} />}
        </button>
      </div>

      {menuOpen && (
        <div className="border-t border-[var(--color-border)] bg-[var(--color-background)]/95 backdrop-blur-lg lg:hidden">
          <nav className="flex flex-col items-center gap-4 py-6">
            {navLinks.map((l) => (
              <a
                key={l.href}
                href={l.href}
                onClick={(e) => handleNavClick(e, l.href)}
                className="text-base font-medium text-[var(--color-foreground)]"
              >
                {l.label}
              </a>
            ))}
            <a
              href="#products"
              onClick={(e) => handleNavClick(e, "#products")}
              className="bg-gradient-gold mt-2 rounded-lg px-6 py-2.5 text-sm font-medium text-[var(--color-primary-foreground)] shadow-[var(--shadow-gold)]"
            >
              Shop Now
            </a>
            <a
              href="#gifting"
              onClick={(e) => handleNavClick(e, "#gifting")}
              className="rounded-lg border border-[var(--color-border)] px-6 py-2.5 text-sm font-medium text-[var(--color-foreground)]"
            >
              Bulk Enquiry
            </a>
          </nav>
        </div>
      )}
    </header>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add sticky header with blur-on-scroll and mobile menu"
```

---

## Task 6: Hero Section

**Files:**
- Create: `nectabee/components/sections/Hero.tsx`

- [ ] **Step 1: Create Hero component**

Create `nectabee/components/sections/Hero.tsx`:

```tsx
import Image from "next/image";
import ScrollReveal from "@/components/ScrollReveal";

export default function Hero() {
  return (
    <section id="home" className="flex min-h-screen items-center pt-20">
      <div className="mx-auto grid max-w-[var(--container-max-width)] items-center gap-12 px-4 lg:grid-cols-2 lg:px-8">
        <ScrollReveal>
          <div className="space-y-8">
            <h1 className="font-[family-name:var(--font-heading)] text-5xl font-bold leading-[1.06] text-[var(--color-foreground)] md:text-6xl lg:text-7xl">
              Honey.<br />
              <span className="text-gradient-gold">Refined by Nature.</span>
            </h1>
            <p className="max-w-lg text-lg leading-relaxed text-[var(--color-muted)] md:text-xl">
              From the journey of a bee... to your home.
            </p>
            <div className="flex flex-wrap items-center gap-6 text-sm font-medium text-[var(--color-muted)]">
              <span className="flex items-center gap-2">
                <span className="h-2 w-2 rounded-full bg-[var(--color-primary)]" />
                2,000+ Active Bee Boxes
              </span>
              <span className="flex items-center gap-2">
                <span className="h-2 w-2 rounded-full bg-[var(--color-primary)]" />
                Producer-Managed Apiaries
              </span>
            </div>
            <p className="text-sm italic text-[var(--color-muted)]">
              Guided by award-winning leaders in agriculture and honey expertise.
            </p>
            <div className="flex flex-wrap gap-4 pt-2">
              <a
                href="#products"
                className="bg-gradient-gold rounded-xl px-8 py-3.5 text-base font-medium text-[var(--color-primary-foreground)] shadow-[var(--shadow-gold)] transition-all hover:-translate-y-0.5 hover:shadow-lg"
              >
                Explore Honey
              </a>
              <a
                href="#gifting"
                className="rounded-xl border-2 border-[var(--color-primary)] px-8 py-3.5 text-base font-medium text-[var(--color-foreground)] transition-all hover:bg-[var(--color-primary)] hover:text-[var(--color-primary-foreground)]"
              >
                Gifting & Bulk
              </a>
            </div>
          </div>
        </ScrollReveal>
        <ScrollReveal delay={0.2}>
          <div className="flex justify-center lg:justify-end">
            <Image
              src="/images/hero-honey.png"
              alt="NectaBee premium honey bottle"
              width={500}
              height={600}
              priority
              className="w-full max-w-md animate-[float_4s_ease-in-out_infinite] drop-shadow-2xl lg:max-w-lg"
            />
          </div>
        </ScrollReveal>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add two-column hero section with headline and bottle image"
```

---

## Task 7: Story Section

**Files:**
- Create: `nectabee/components/sections/StorySection.tsx`

- [ ] **Step 1: Create StorySection component**

Create `nectabee/components/sections/StorySection.tsx`:

```tsx
"use client";

import Image from "next/image";
import ScrollReveal from "@/components/ScrollReveal";

const storyLines = [
  "I travel through blossoms across fields and forests.",
  "I gather nectar shaped by seasons.",
  "I turn patience into sweetness.",
  "I work with nature, not against it.",
  "And through NectaBee, my journey reaches your home.",
];

export default function StorySection() {
  return (
    <section id="story" className="relative overflow-hidden py-32 lg:py-40">
      <div className="absolute inset-0 bg-gradient-to-b from-[var(--color-primary)]/3 via-transparent to-[var(--color-primary)]/3" />
      <div className="relative mx-auto max-w-2xl px-4 text-center">
        <ScrollReveal>
          <p className="mb-4 text-sm font-medium uppercase tracking-widest text-[var(--color-primary)]">
            Our Story
          </p>
          <h2 className="font-[family-name:var(--font-heading)] mb-8 text-4xl font-bold text-[var(--color-foreground)] md:text-5xl lg:text-6xl">
            &ldquo;I am <span className="text-gradient-gold">NectaBee</span>.&rdquo;
          </h2>
        </ScrollReveal>

        <ScrollReveal delay={0.15}>
          <div className="relative mx-auto mb-14 h-24 w-24">
            <div className="absolute inset-0 animate-pulse rounded-full bg-[var(--color-primary)]/10" />
            <Image
              src="/images/bee-mascot.png"
              alt="NectaBee bee mascot"
              width={96}
              height={96}
              className="relative h-full w-full animate-[float_4s_ease-in-out_infinite] object-contain drop-shadow-lg"
              loading="lazy"
            />
          </div>
        </ScrollReveal>

        <div className="space-y-8">
          {storyLines.map((line, i) => (
            <ScrollReveal key={i} delay={0.2 + i * 0.15}>
              <p className="text-lg font-light italic leading-relaxed text-[var(--color-muted)] md:text-xl">
                &ldquo;{line}&rdquo;
              </p>
            </ScrollReveal>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add story section with bee voice narrative"
```

---

## Task 8: Problem Section

**Files:**
- Create: `nectabee/components/sections/ProblemSection.tsx`

- [ ] **Step 1: Create ProblemSection component**

Create `nectabee/components/sections/ProblemSection.tsx`:

```tsx
import { AlertTriangle, ArrowRight } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

const chainSteps = ["Multiple Farmers", "Aggregators", "Blending Units", "Packaging", "Consumer"];

export default function ProblemSection() {
  return (
    <section className="bg-[var(--color-secondary)] py-24 lg:py-32">
      <div className="mx-auto grid max-w-[var(--container-max-width)] items-center gap-16 px-4 lg:grid-cols-2 lg:px-8">
        <ScrollReveal>
          <div className="space-y-6">
            <h2 className="font-[family-name:var(--font-heading)] text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
              Why the Honey System Needed Change
            </h2>
            <p className="leading-relaxed text-[var(--color-muted)]">
              Across many honey supply chains, purity challenges begin long before honey reaches the jar. Fragmented sourcing, aggregator pressure, and inconsistent harvesting practices often affect quality and trust.
            </p>
            <p className="leading-relaxed text-[var(--color-muted)]">
              The issue is not the honey itself.{" "}
              <span className="font-medium text-[var(--color-foreground)]">
                The issue is the system behind it.
              </span>
            </p>
          </div>
        </ScrollReveal>
        <ScrollReveal delay={0.2}>
          <div className="space-y-4 rounded-2xl bg-[var(--color-card)] p-8 shadow-[var(--shadow-card)]">
            <p className="mb-6 text-sm font-medium uppercase tracking-wider text-[var(--color-muted)]">
              Traditional Supply Chain
            </p>
            {chainSteps.map((step, i) => (
              <div key={step} className="flex items-center gap-3">
                <div className="flex h-10 w-10 items-center justify-center rounded-lg bg-[var(--color-destructive)]/10 text-[var(--color-destructive)]">
                  <AlertTriangle size={18} />
                </div>
                <span className="font-medium text-[var(--color-foreground)]">{step}</span>
                {i < chainSteps.length - 1 && (
                  <ArrowRight size={16} className="ml-auto text-[var(--color-muted)]" />
                )}
              </div>
            ))}
            <p className="border-t border-[var(--color-border)] pt-4 text-xs text-[var(--color-muted)]">
              Each step adds opacity. Quality & trust erode.
            </p>
          </div>
        </ScrollReveal>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add problem section with supply chain infographic"
```

---

## Task 9: Solution Section

**Files:**
- Create: `nectabee/components/sections/SolutionSection.tsx`

- [ ] **Step 1: Create SolutionSection component**

Create `nectabee/components/sections/SolutionSection.tsx`:

```tsx
import { TreePine, Map, Droplets, ScanSearch } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

const features = [
  { icon: TreePine, title: "Producer-Managed Apiaries", desc: "Our apiaries are directly managed — not outsourced to aggregators." },
  { icon: Map, title: "Migration-Based Beekeeping", desc: "Hives migrate with seasons to access the best nectar sources." },
  { icon: Droplets, title: "Controlled Extraction", desc: "Extraction follows strict quality-first protocols at every stage." },
  { icon: ScanSearch, title: "Traceable Supply", desc: "Every jar is traceable back to its origin apiary and harvest batch." },
];

export default function SolutionSection() {
  return (
    <section className="py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 text-center lg:px-8">
        <ScrollReveal>
          <h2 className="font-[family-name:var(--font-heading)] mb-4 text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
            So we built a different approach.
          </h2>
          <p className="mx-auto mb-16 max-w-lg text-[var(--color-muted)]">
            Not controlled by layers. Controlled at source.
          </p>
        </ScrollReveal>
        <div className="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
          {features.map((f, i) => (
            <ScrollReveal key={f.title} delay={i * 0.1}>
              <div className="rounded-2xl bg-[var(--color-card)] p-8 shadow-[var(--shadow-card)] transition-all duration-300 hover:-translate-y-1 hover:shadow-[var(--shadow-premium)]">
                <div className="mx-auto mb-6 flex h-14 w-14 items-center justify-center rounded-xl bg-[var(--color-primary)]/10">
                  <f.icon className="text-[var(--color-primary)]" size={26} />
                </div>
                <h3 className="font-[family-name:var(--font-heading)] mb-3 text-lg font-semibold text-[var(--color-foreground)]">
                  {f.title}
                </h3>
                <p className="text-sm leading-relaxed text-[var(--color-muted)]">{f.desc}</p>
              </div>
            </ScrollReveal>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add solution section with 4 feature cards"
```

---

## Task 10: Authority Section

**Files:**
- Create: `nectabee/components/sections/AuthoritySection.tsx`

- [ ] **Step 1: Create AuthoritySection component**

Create `nectabee/components/sections/AuthoritySection.tsx`:

```tsx
import { Award, Star } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

const leaders = [
  { name: "Hukamchand Patidar", role: "Padma Shri Awardee", desc: "Pioneer in organic farming with decades of agricultural leadership.", featured: true },
  { name: "Om Prakash Patidar", role: "National Awardee", desc: "Recognized for transforming modern agricultural practices.", featured: true },
  { name: "Inderraj Patidar", role: "Honey Expert", desc: "Trained 10,000+ farmers in scientific beekeeping methods.", featured: false },
  { name: "Jagdish Patidar", role: "Apiary Operations", desc: "Leads apiary operations and agricultural innovation.", featured: false },
  { name: "Parmeshwar Patidar", role: "Branding & Strategy", desc: "Drives agriculture-led branding and market strategy.", featured: false },
  { name: "Smit Rawat", role: "Business Strategy", desc: "Scales business operations and market expansion.", featured: false },
];

export default function AuthoritySection() {
  const featured = leaders.filter((l) => l.featured);
  const team = leaders.filter((l) => !l.featured);

  return (
    <section id="authority" className="bg-[var(--color-secondary)]/50 py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 lg:px-8">
        <ScrollReveal>
          <div className="mb-16 text-center">
            <h2 className="font-[family-name:var(--font-heading)] mb-4 text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
              Where Farming Legacy Meets Honey Expertise
            </h2>
            <p className="mx-auto max-w-xl text-[var(--color-muted)]">
              Backed by award-winning agriculturalists and domain experts.
            </p>
          </div>
        </ScrollReveal>

        {/* Featured leaders — 2 large cards */}
        <div className="mx-auto mb-8 grid max-w-3xl gap-6 sm:grid-cols-2">
          {featured.map((l, i) => (
            <ScrollReveal key={l.name} delay={i * 0.1}>
              <div className="rounded-2xl bg-[var(--color-card)] p-10 shadow-[var(--shadow-card)] ring-1 ring-[var(--color-primary)]/20 transition-all duration-300 hover:-translate-y-1 hover:shadow-[var(--shadow-premium)]">
                <div className="mx-auto mb-5 flex h-16 w-16 items-center justify-center rounded-full bg-[var(--color-primary)]/10">
                  <Award className="text-[var(--color-primary)]" size={28} />
                </div>
                <h3 className="font-[family-name:var(--font-heading)] text-center text-lg font-semibold text-[var(--color-foreground)]">
                  {l.name}
                </h3>
                <p className="mb-3 text-center text-sm font-medium text-[var(--color-primary)]">{l.role}</p>
                <p className="text-center text-sm leading-relaxed text-[var(--color-muted)]">{l.desc}</p>
              </div>
            </ScrollReveal>
          ))}
        </div>

        {/* Team — 4 smaller cards */}
        <div className="mx-auto grid max-w-5xl gap-6 sm:grid-cols-2 lg:grid-cols-4">
          {team.map((l, i) => (
            <ScrollReveal key={l.name} delay={0.2 + i * 0.08}>
              <div className="rounded-2xl bg-[var(--color-card)] p-8 shadow-[var(--shadow-card)] transition-all duration-300 hover:-translate-y-1 hover:shadow-[var(--shadow-premium)]">
                <div className="mx-auto mb-5 flex h-14 w-14 items-center justify-center rounded-full bg-[var(--color-primary)]/10">
                  <Star className="text-[var(--color-primary)]" size={22} />
                </div>
                <h3 className="font-[family-name:var(--font-heading)] text-center text-base font-semibold text-[var(--color-foreground)]">
                  {l.name}
                </h3>
                <p className="mb-2 text-center text-sm font-medium text-[var(--color-primary)]">{l.role}</p>
                <p className="text-center text-sm leading-relaxed text-[var(--color-muted)]">{l.desc}</p>
              </div>
            </ScrollReveal>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add authority section with featured leaders and team cards"
```

---

## Task 11: Journey Section

**Files:**
- Create: `nectabee/components/sections/JourneySection.tsx`

- [ ] **Step 1: Create JourneySection component**

Create `nectabee/components/sections/JourneySection.tsx`:

```tsx
import { Flower2, RefreshCcw, Hand, TestTube2, Package, Truck } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

const steps = [
  { icon: Flower2, label: "Nectar Collection", desc: "Bees gather nectar from seasonal blossoms." },
  { icon: RefreshCcw, label: "Natural Transformation", desc: "Enzymes and evaporation create pure honey." },
  { icon: Hand, label: "Responsible Harvest", desc: "Frames are harvested with bee welfare in mind." },
  { icon: TestTube2, label: "Quality Testing", desc: "Every batch undergoes rigorous lab testing." },
  { icon: Package, label: "Careful Bottling", desc: "Bottled in a controlled, hygienic environment." },
  { icon: Truck, label: "Delivered to You", desc: "From our apiary directly to your doorstep." },
];

export default function JourneySection() {
  return (
    <section className="py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 lg:px-8">
        <ScrollReveal>
          <h2 className="font-[family-name:var(--font-heading)] mb-4 text-center text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
            From Hive to Your Home
          </h2>
          <p className="mx-auto mb-16 max-w-lg text-center text-[var(--color-muted)]">
            Managed at every step.
          </p>
        </ScrollReveal>
        <div className="grid gap-6 sm:grid-cols-2 lg:grid-cols-6">
          {steps.map((s, i) => (
            <ScrollReveal key={s.label} delay={i * 0.08}>
              <div className="space-y-4 text-center">
                <div className="relative">
                  <div className="mx-auto flex h-16 w-16 items-center justify-center rounded-2xl bg-[var(--color-primary)]/10">
                    <s.icon className="text-[var(--color-primary)]" size={28} />
                  </div>
                  <span className="absolute -right-2 -top-2 flex h-7 w-7 items-center justify-center rounded-full bg-[var(--color-primary)] text-xs font-bold text-[var(--color-primary-foreground)]">
                    {i + 1}
                  </span>
                </div>
                <h3 className="font-[family-name:var(--font-heading)] text-sm font-semibold text-[var(--color-foreground)]">
                  {s.label}
                </h3>
                <p className="text-xs leading-relaxed text-[var(--color-muted)]">{s.desc}</p>
              </div>
            </ScrollReveal>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add journey section with 6-step hive-to-home flow"
```

---

## Task 12: Apiary Section

**Files:**
- Create: `nectabee/components/sections/ApiarySection.tsx`

- [ ] **Step 1: Create ApiarySection component**

Create `nectabee/components/sections/ApiarySection.tsx`:

```tsx
import Image from "next/image";
import ScrollReveal from "@/components/ScrollReveal";

export default function ApiarySection() {
  return (
    <section className="relative">
      <ScrollReveal>
        <div className="relative h-[500px] overflow-hidden lg:h-[600px]">
          <Image
            src="/images/apiary-landscape.jpg"
            alt="NectaBee apiaries in flowering meadow"
            fill
            className="object-cover"
            loading="lazy"
          />
          <div className="absolute inset-0 bg-gradient-to-t from-[var(--color-ink)]/80 via-[var(--color-ink)]/40 to-transparent" />
          <div className="absolute bottom-0 left-0 right-0 p-8 lg:p-16">
            <div className="mx-auto max-w-[var(--container-max-width)]">
              <h2 className="font-[family-name:var(--font-heading)] mb-4 text-3xl font-bold text-[var(--color-cream)] md:text-5xl">
                From Our Apiaries
              </h2>
              <p className="mb-4 text-xl font-medium text-[var(--color-cream)]/90">
                Not sourced. Managed.
              </p>
              <p className="max-w-xl leading-relaxed text-[var(--color-cream)]/70">
                Our migration-based beekeeping system moves hives across regions following seasonal floral blooms — ensuring bees access the richest nectar sources while supporting natural pollination cycles.
              </p>
            </div>
          </div>
        </div>
      </ScrollReveal>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add full-width apiary section with image overlay"
```

---

## Task 13: Product Section

**Files:**
- Create: `nectabee/components/sections/ProductSection.tsx`

- [ ] **Step 1: Create ProductSection component**

Create `nectabee/components/sections/ProductSection.tsx`:

```tsx
import Image from "next/image";
import ScrollReveal from "@/components/ScrollReveal";

const products = [
  { name: "Tulsi Honey", desc: "Infused with the essence of holy basil blossoms. Known for immunity and wellness.", img: "/images/honey-tulsi.jpg" },
  { name: "Acacia Honey", desc: "Light, floral, and slow to crystallize. A refined choice for everyday use.", img: "/images/honey-acacia.jpg" },
  { name: "Vitex Honey", desc: "Rich and aromatic, sourced from vitex tree blossoms during monsoon migration.", img: "/images/honey-vitex.jpg" },
  { name: "Mustard Honey", desc: "Creamy, thick, and earthy. Harvested from vast mustard fields in winter.", img: "/images/honey-mustard.jpg" },
];

export default function ProductSection() {
  return (
    <section id="products" className="py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 lg:px-8">
        <ScrollReveal>
          <h2 className="font-[family-name:var(--font-heading)] mb-4 text-center text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
            Our Honey
          </h2>
          <p className="mx-auto mb-16 max-w-lg text-center text-[var(--color-muted)]">
            Pure. Floral. Intentional.
          </p>
        </ScrollReveal>
        <div className="grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
          {products.map((p, i) => (
            <ScrollReveal key={p.name} delay={i * 0.1}>
              <div className="group overflow-hidden rounded-2xl bg-[var(--color-card)] shadow-[var(--shadow-card)] transition-all duration-300 hover:-translate-y-2 hover:shadow-[var(--shadow-premium)]">
                <div className="aspect-square overflow-hidden bg-[var(--color-cream-dark)]">
                  <Image
                    src={p.img}
                    alt={p.name}
                    width={400}
                    height={400}
                    className="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
                    loading="lazy"
                  />
                </div>
                <div className="space-y-3 p-6">
                  <h3 className="font-[family-name:var(--font-heading)] text-lg font-semibold text-[var(--color-foreground)]">
                    {p.name}
                  </h3>
                  <p className="text-sm leading-relaxed text-[var(--color-muted)]">{p.desc}</p>
                  <span className="inline-block text-sm font-medium text-[var(--color-primary)] transition-colors hover:text-[var(--color-gold-deep)]">
                    View Honey &rarr;
                  </span>
                </div>
              </div>
            </ScrollReveal>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add product section with 4 honey variant cards"
```

---

## Task 14: Why NectaBee Section

**Files:**
- Create: `nectabee/components/sections/WhySection.tsx`

- [ ] **Step 1: Create WhySection component**

Create `nectabee/components/sections/WhySection.tsx`:

```tsx
import { Leaf, Heart, MapPin, ShieldCheck } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

const pillars = [
  { icon: Leaf, title: "Producer-Managed", desc: "Direct control from apiary to jar — no middlemen." },
  { icon: Heart, title: "Bee-First", desc: "Colony health and welfare guide every harvest decision." },
  { icon: MapPin, title: "Traceable", desc: "Know exactly where your honey comes from — every batch." },
  { icon: ShieldCheck, title: "Premium Presentation", desc: "Global-grade packaging designed for gifting and export." },
];

export default function WhySection() {
  return (
    <section className="bg-[var(--color-secondary)]/50 py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 lg:px-8">
        <ScrollReveal>
          <h2 className="font-[family-name:var(--font-heading)] mb-16 text-center text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
            Why NectaBee
          </h2>
        </ScrollReveal>
        <div className="grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
          {pillars.map((p, i) => (
            <ScrollReveal key={p.title} delay={i * 0.1}>
              <div className="space-y-4 p-6 text-center">
                <div className="mx-auto flex h-14 w-14 items-center justify-center rounded-full bg-[var(--color-primary)]/10">
                  <p.icon className="text-[var(--color-primary)]" size={26} />
                </div>
                <h3 className="font-[family-name:var(--font-heading)] text-lg font-semibold text-[var(--color-foreground)]">
                  {p.title}
                </h3>
                <p className="text-sm leading-relaxed text-[var(--color-muted)]">{p.desc}</p>
              </div>
            </ScrollReveal>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add Why NectaBee section with 4 pillar cards"
```

---

## Task 15: Gifting Section

**Files:**
- Create: `nectabee/components/sections/GiftingSection.tsx`

- [ ] **Step 1: Create GiftingSection component**

Create `nectabee/components/sections/GiftingSection.tsx`:

```tsx
import Image from "next/image";
import ScrollReveal from "@/components/ScrollReveal";

export default function GiftingSection() {
  return (
    <section id="gifting" className="py-24 lg:py-32">
      <div className="mx-auto grid max-w-[var(--container-max-width)] items-center gap-16 px-4 lg:grid-cols-2 lg:px-8">
        <ScrollReveal>
          <div className="overflow-hidden rounded-2xl shadow-[var(--shadow-premium)]">
            <Image
              src="/images/gift-box.jpg"
              alt="NectaBee luxury honey gift box"
              width={600}
              height={500}
              className="h-full w-full object-cover"
              loading="lazy"
            />
          </div>
        </ScrollReveal>
        <ScrollReveal delay={0.15}>
          <div className="space-y-6">
            <h2 className="font-[family-name:var(--font-heading)] text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
              A gift that shows care, not sugar.
            </h2>
            <p className="leading-relaxed text-[var(--color-muted)]">
              NectaBee gift sets are crafted for those who appreciate authenticity. Whether it&apos;s a personal gesture or a corporate gift, our curated honey boxes bring warmth, wellness, and elegance.
            </p>
            <ul className="space-y-2 text-[var(--color-muted)]">
              <li className="flex items-center gap-2">
                <span className="h-1.5 w-1.5 rounded-full bg-[var(--color-primary)]" />
                Personal gifting
              </li>
              <li className="flex items-center gap-2">
                <span className="h-1.5 w-1.5 rounded-full bg-[var(--color-primary)]" />
                Corporate gifting
              </li>
              <li className="flex items-center gap-2">
                <span className="h-1.5 w-1.5 rounded-full bg-[var(--color-primary)]" />
                Festive hampers
              </li>
              <li className="flex items-center gap-2">
                <span className="h-1.5 w-1.5 rounded-full bg-[var(--color-primary)]" />
                Return gifts
              </li>
            </ul>
            <div className="flex flex-wrap gap-4 pt-4">
              <a
                href="#contact"
                className="bg-gradient-gold rounded-xl px-6 py-3 text-sm font-medium text-[var(--color-primary-foreground)] shadow-[var(--shadow-gold)] transition-opacity hover:opacity-90"
              >
                Request Catalogue
              </a>
              <a
                href="#contact"
                className="rounded-xl border border-[var(--color-border)] px-6 py-3 text-sm font-medium text-[var(--color-foreground)] transition-colors hover:bg-[var(--color-secondary)]"
              >
                Bulk Enquiry
              </a>
            </div>
          </div>
        </ScrollReveal>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add gifting section with split layout"
```

---

## Task 16: B2B Section

**Files:**
- Create: `nectabee/components/sections/B2BSection.tsx`

- [ ] **Step 1: Create B2BSection component**

Create `nectabee/components/sections/B2BSection.tsx`:

```tsx
import { PackageCheck, Tag, Box, Handshake } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

const features = [
  { icon: PackageCheck, title: "Producer-Managed Supply", desc: "Direct from our apiaries — no aggregator uncertainty." },
  { icon: Tag, title: "Private Label", desc: "Launch your own honey brand with our white-label solutions." },
  { icon: Box, title: "Custom Packaging", desc: "Tailored packaging to match your brand identity." },
  { icon: Handshake, title: "Traceable Ecosystem", desc: "Full batch traceability for premium brand credibility." },
];

export default function B2BSection() {
  return (
    <section id="b2b" className="bg-[var(--color-secondary)]/50 py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 lg:px-8">
        <ScrollReveal>
          <div className="mx-auto mb-16 max-w-2xl text-center">
            <h2 className="font-[family-name:var(--font-heading)] mb-4 text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
              For Brands That Value Purity
            </h2>
            <p className="text-[var(--color-muted)]">
              Premium honey supply for FMCG brands, wellness companies, and distributors who want traceable, producer-managed sourcing.
            </p>
          </div>
        </ScrollReveal>
        <div className="mx-auto grid max-w-4xl gap-6 sm:grid-cols-2 lg:grid-cols-4">
          {features.map((f, i) => (
            <ScrollReveal key={f.title} delay={i * 0.1}>
              <div className="rounded-2xl bg-[var(--color-card)] p-8 shadow-[var(--shadow-card)] transition-all duration-300 hover:-translate-y-1 hover:shadow-[var(--shadow-premium)]">
                <div className="mx-auto mb-5 flex h-14 w-14 items-center justify-center rounded-xl bg-[var(--color-primary)]/10">
                  <f.icon className="text-[var(--color-primary)]" size={26} />
                </div>
                <h3 className="font-[family-name:var(--font-heading)] mb-2 text-center text-base font-semibold text-[var(--color-foreground)]">
                  {f.title}
                </h3>
                <p className="text-center text-sm leading-relaxed text-[var(--color-muted)]">{f.desc}</p>
              </div>
            </ScrollReveal>
          ))}
        </div>
        <ScrollReveal delay={0.4}>
          <div className="mt-12 text-center">
            <a
              href="#contact"
              className="bg-gradient-gold inline-block rounded-xl px-8 py-3.5 font-medium text-[var(--color-primary-foreground)] shadow-[var(--shadow-gold)] transition-opacity hover:opacity-90"
            >
              Discuss Supply Partnership
            </a>
          </div>
        </ScrollReveal>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add B2B supply section with premium tone"
```

---

## Task 17: Bee Ethics Section (Hexagon Grid)

**Files:**
- Create: `nectabee/components/sections/BeeEthicsSection.tsx`

- [ ] **Step 1: Create BeeEthicsSection component with hexagon grid**

Create `nectabee/components/sections/BeeEthicsSection.tsx`:

```tsx
import { Hexagon } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

const principles = [
  { title: "Producer-Managed Apiaries", desc: "Direct oversight at every stage of production." },
  { title: "Bee-First Harvesting", desc: "Colony health always takes priority over yield." },
  { title: "Responsible Handling", desc: "Gentle extraction preserves natural enzymes." },
  { title: "Biodiverse Forage", desc: "Seasonal migration supports diverse floral access." },
  { title: "Long-Term Colony Care", desc: "Sustainable practices for colony longevity." },
  { title: "Hive-to-Jar Oversight", desc: "Complete traceability through every step." },
];

export default function BeeEthicsSection() {
  return (
    <section className="py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 text-center lg:px-8">
        <ScrollReveal>
          <h2 className="font-[family-name:var(--font-heading)] mb-4 text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
            Bee Ethics & Stewardship
          </h2>
          <p className="mx-auto mb-16 max-w-lg text-[var(--color-muted)]">
            Bee-first isn&apos;t marketing. It&apos;s how we decide what to take — and what to leave.
          </p>
        </ScrollReveal>
        <div className="mx-auto grid max-w-3xl grid-cols-2 gap-6 md:grid-cols-3">
          {principles.map((p, i) => (
            <ScrollReveal key={p.title} delay={i * 0.08}>
              <div className="flex flex-col items-center gap-3 rounded-2xl bg-[var(--color-card)] p-6 shadow-[var(--shadow-card)] transition-all duration-300 hover:-translate-y-1 hover:shadow-[var(--shadow-premium)]">
                <Hexagon className="text-[var(--color-primary)]/30" size={40} strokeWidth={1.5} />
                <h3 className="text-sm font-semibold leading-snug text-[var(--color-foreground)]">
                  {p.title}
                </h3>
                <p className="text-xs leading-relaxed text-[var(--color-muted)]">{p.desc}</p>
              </div>
            </ScrollReveal>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add bee ethics section with hexagon grid layout"
```

---

## Task 18: Traceability Section

**Files:**
- Create: `nectabee/components/sections/TraceabilitySection.tsx`

- [ ] **Step 1: Create TraceabilitySection component**

Create `nectabee/components/sections/TraceabilitySection.tsx`:

```tsx
import { ArrowRight } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

const steps = ["Apiary", "Harvest", "Process", "Test", "Pack", "Deliver"];

export default function TraceabilitySection() {
  return (
    <section className="bg-[var(--color-secondary)]/50 py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 text-center lg:px-8">
        <ScrollReveal>
          <h2 className="font-[family-name:var(--font-heading)] mb-4 text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
            From Apiary to Jar
          </h2>
          <p className="mx-auto mb-16 max-w-lg text-[var(--color-muted)]">
            Every drop has a journey. And every journey is traceable.
          </p>
        </ScrollReveal>
        <ScrollReveal delay={0.15}>
          <div className="flex flex-wrap items-center justify-center gap-4">
            {steps.map((s, i) => (
              <div key={s} className="flex items-center gap-4">
                <div className="rounded-xl bg-[var(--color-card)] px-6 py-4 font-[family-name:var(--font-heading)] font-semibold text-[var(--color-foreground)] shadow-[var(--shadow-card)]">
                  {s}
                </div>
                {i < steps.length - 1 && (
                  <ArrowRight className="hidden text-[var(--color-primary)] sm:block" size={20} />
                )}
              </div>
            ))}
          </div>
        </ScrollReveal>
        <ScrollReveal delay={0.3}>
          <div className="mx-auto mt-12 max-w-md rounded-xl border border-dashed border-[var(--color-primary)]/30 p-6">
            <p className="text-sm text-[var(--color-muted)]">
              <span className="font-medium text-[var(--color-foreground)]">Scan-to-trace (coming soon)</span>
              <br />
              Batch ID / QR format placeholder for future integration.
            </p>
          </div>
        </ScrollReveal>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add traceability section with flow visualization"
```

---

## Task 19: FAQ Section

**Files:**
- Create: `nectabee/components/sections/FAQSection.tsx`

- [ ] **Step 1: Create FAQSection component**

Create `nectabee/components/sections/FAQSection.tsx`:

```tsx
"use client";

import { Accordion, AccordionContent, AccordionItem, AccordionTrigger } from "@/components/ui/accordion";
import ScrollReveal from "@/components/ScrollReveal";

const faqs = [
  { q: "What is flora honey?", a: "Flora honey refers to honey produced from specific floral sources. Each variety — Tulsi, Acacia, Vitex, Mustard — carries the unique flavor profile and properties of its source bloom." },
  { q: "Does honey crystallize?", a: "Yes, crystallization is a natural sign of purity. Some varieties like Mustard honey crystallize faster due to higher glucose content. Gently warm the jar in lukewarm water to return it to liquid form." },
  { q: "How is NectaBee different?", a: "We manage our own apiaries and beekeeping operations. Unlike commercial brands that source from aggregators, we control quality from hive to jar with full batch traceability." },
  { q: "Do you offer gifting?", a: "Yes. We offer personal gifting, corporate gift sets, festive hampers, and custom packaging for weddings and events. Contact us for a gifting catalogue." },
  { q: "Do you supply to brands?", a: "Absolutely. We offer bulk supply, private label, and custom packaging for FMCG brands, wellness companies, and distributors. Reach out through our contact form." },
];

export default function FAQSection() {
  return (
    <section className="py-24 lg:py-32">
      <div className="mx-auto max-w-3xl px-4 lg:px-8">
        <ScrollReveal>
          <h2 className="font-[family-name:var(--font-heading)] mb-16 text-center text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
            Frequently Asked Questions
          </h2>
        </ScrollReveal>
        <ScrollReveal delay={0.1}>
          <Accordion type="single" collapsible className="space-y-3">
            {faqs.map((f, i) => (
              <AccordionItem
                key={i}
                value={`faq-${i}`}
                className="rounded-xl border border-[var(--color-border)] bg-[var(--color-card)] px-6 shadow-[var(--shadow-card)]"
              >
                <AccordionTrigger className="py-5 text-left font-[family-name:var(--font-heading)] text-base font-medium text-[var(--color-foreground)] hover:no-underline">
                  {f.q}
                </AccordionTrigger>
                <AccordionContent className="pb-5 leading-relaxed text-[var(--color-muted)]">
                  {f.a}
                </AccordionContent>
              </AccordionItem>
            ))}
          </Accordion>
        </ScrollReveal>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add FAQ section with accordion layout"
```

---

## Task 20: Contact Section

**Files:**
- Create: `nectabee/components/sections/ContactSection.tsx`

- [ ] **Step 1: Create ContactSection component with form**

Create `nectabee/components/sections/ContactSection.tsx`:

```tsx
"use client";

import { useState } from "react";
import { Mail, Phone, MapPin } from "lucide-react";
import ScrollReveal from "@/components/ScrollReveal";

export default function ContactSection() {
  const [submitted, setSubmitted] = useState(false);

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const form = e.currentTarget;
    const data = new FormData(form);
    const name = data.get("name") as string;
    const email = data.get("email") as string;
    const phone = data.get("phone") as string;
    const message = data.get("message") as string;

    const subject = encodeURIComponent(`Website Enquiry — ${name || "Visitor"}`);
    const body = encodeURIComponent(
      `Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`
    );
    window.location.href = `mailto:hello@nectabee.com?subject=${subject}&body=${body}`;
    setSubmitted(true);
  };

  return (
    <section id="contact" className="bg-[var(--color-secondary)]/50 py-24 lg:py-32">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 lg:px-8">
        <ScrollReveal>
          <h2 className="font-[family-name:var(--font-heading)] mb-16 text-center text-3xl font-bold text-[var(--color-foreground)] md:text-4xl">
            Get in Touch
          </h2>
        </ScrollReveal>
        <div className="mx-auto grid max-w-5xl gap-16 lg:grid-cols-2">
          <ScrollReveal>
            <div className="space-y-8">
              <p className="leading-relaxed text-[var(--color-muted)]">
                For collaborations, export, gifting, or retail enquiries — we&apos;d love to hear from you.
              </p>
              <div className="space-y-5">
                <div className="flex items-center gap-4">
                  <div className="flex h-11 w-11 items-center justify-center rounded-lg bg-[var(--color-primary)]/10">
                    <Mail className="text-[var(--color-primary)]" size={20} />
                  </div>
                  <div>
                    <p className="text-sm text-[var(--color-muted)]">Email</p>
                    <p className="font-medium text-[var(--color-foreground)]">hello@nectabee.com</p>
                  </div>
                </div>
                <div className="flex items-center gap-4">
                  <div className="flex h-11 w-11 items-center justify-center rounded-lg bg-[var(--color-primary)]/10">
                    <Mail className="text-[var(--color-primary)]" size={20} />
                  </div>
                  <div>
                    <p className="text-sm text-[var(--color-muted)]">Export</p>
                    <p className="font-medium text-[var(--color-foreground)]">export@nectabee.com</p>
                  </div>
                </div>
                <div className="flex items-center gap-4">
                  <div className="flex h-11 w-11 items-center justify-center rounded-lg bg-[var(--color-primary)]/10">
                    <Mail className="text-[var(--color-primary)]" size={20} />
                  </div>
                  <div>
                    <p className="text-sm text-[var(--color-muted)]">Partnerships</p>
                    <p className="font-medium text-[var(--color-foreground)]">partnerships@nectabee.com</p>
                  </div>
                </div>
                <div className="flex items-center gap-4">
                  <div className="flex h-11 w-11 items-center justify-center rounded-lg bg-[var(--color-primary)]/10">
                    <Phone className="text-[var(--color-primary)]" size={20} />
                  </div>
                  <div>
                    <p className="text-sm text-[var(--color-muted)]">Phone</p>
                    <p className="font-medium text-[var(--color-foreground)]">+91 98765 43210</p>
                  </div>
                </div>
                <div className="flex items-center gap-4">
                  <div className="flex h-11 w-11 items-center justify-center rounded-lg bg-[var(--color-primary)]/10">
                    <MapPin className="text-[var(--color-primary)]" size={20} />
                  </div>
                  <div>
                    <p className="text-sm text-[var(--color-muted)]">Address</p>
                    <p className="font-medium text-[var(--color-foreground)]">Madhya Pradesh, India</p>
                  </div>
                </div>
              </div>
            </div>
          </ScrollReveal>
          <ScrollReveal delay={0.15}>
            {submitted ? (
              <div className="rounded-2xl bg-[var(--color-card)] p-12 text-center shadow-[var(--shadow-card)]">
                <p className="font-[family-name:var(--font-heading)] mb-2 text-xl font-semibold text-[var(--color-foreground)]">
                  Thank you!
                </p>
                <p className="text-[var(--color-muted)]">
                  We&apos;ll get back to you within 1-2 business days.
                </p>
              </div>
            ) : (
              <form
                onSubmit={handleSubmit}
                className="space-y-5 rounded-2xl bg-[var(--color-card)] p-8 shadow-[var(--shadow-card)]"
              >
                <input
                  type="text"
                  name="name"
                  placeholder="Name"
                  required
                  className="w-full rounded-xl border border-[var(--color-border)] bg-[var(--color-background)] px-4 py-3 text-sm text-[var(--color-foreground)] focus:outline-none focus:ring-2 focus:ring-[var(--color-primary)]/30"
                />
                <input
                  type="email"
                  name="email"
                  placeholder="Email"
                  required
                  className="w-full rounded-xl border border-[var(--color-border)] bg-[var(--color-background)] px-4 py-3 text-sm text-[var(--color-foreground)] focus:outline-none focus:ring-2 focus:ring-[var(--color-primary)]/30"
                />
                <input
                  type="tel"
                  name="phone"
                  placeholder="Phone"
                  className="w-full rounded-xl border border-[var(--color-border)] bg-[var(--color-background)] px-4 py-3 text-sm text-[var(--color-foreground)] focus:outline-none focus:ring-2 focus:ring-[var(--color-primary)]/30"
                />
                <textarea
                  name="message"
                  placeholder="Message"
                  rows={4}
                  required
                  className="w-full resize-none rounded-xl border border-[var(--color-border)] bg-[var(--color-background)] px-4 py-3 text-sm text-[var(--color-foreground)] focus:outline-none focus:ring-2 focus:ring-[var(--color-primary)]/30"
                />
                <button
                  type="submit"
                  className="bg-gradient-gold w-full rounded-xl py-3 font-medium text-[var(--color-primary-foreground)] shadow-[var(--shadow-premium)] transition-opacity hover:opacity-90"
                >
                  Send Enquiry
                </button>
              </form>
            )}
          </ScrollReveal>
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add contact section with info and mailto form"
```

---

## Task 21: Footer

**Files:**
- Create: `nectabee/components/sections/Footer.tsx`

- [ ] **Step 1: Create Footer component**

Create `nectabee/components/sections/Footer.tsx`:

```tsx
const footerLinks = {
  explore: [
    { label: "Our Honey", href: "#products" },
    { label: "Why NectaBee", href: "#authority" },
    { label: "Traceability", href: "#home" },
    { label: "Our Story", href: "#story" },
  ],
  business: [
    { label: "Gifting", href: "#gifting" },
    { label: "B2B Supply", href: "#b2b" },
    { label: "Contact", href: "#contact" },
  ],
};

export default function Footer() {
  return (
    <footer className="border-t border-[var(--color-border)] py-16">
      <div className="mx-auto max-w-[var(--container-max-width)] px-4 lg:px-8">
        <div className="grid gap-12 md:grid-cols-3">
          <div>
            <p className="font-[family-name:var(--font-heading)] mb-2 text-xl font-bold text-[var(--color-foreground)]">
              Necta<span className="text-[var(--color-primary)]">Bee</span>
            </p>
            <p className="text-sm leading-relaxed text-[var(--color-muted)]">
              A producer-led honey brand, built on stewardship — not shortcuts.
            </p>
          </div>
          <div>
            <p className="mb-4 text-sm font-semibold uppercase tracking-wider text-[var(--color-foreground)]">
              Explore
            </p>
            <ul className="space-y-2">
              {footerLinks.explore.map((l) => (
                <li key={l.label}>
                  <a href={l.href} className="text-sm text-[var(--color-muted)] transition-colors hover:text-[var(--color-foreground)]">
                    {l.label}
                  </a>
                </li>
              ))}
            </ul>
          </div>
          <div>
            <p className="mb-4 text-sm font-semibold uppercase tracking-wider text-[var(--color-foreground)]">
              Business
            </p>
            <ul className="space-y-2">
              {footerLinks.business.map((l) => (
                <li key={l.label}>
                  <a href={l.href} className="text-sm text-[var(--color-muted)] transition-colors hover:text-[var(--color-foreground)]">
                    {l.label}
                  </a>
                </li>
              ))}
            </ul>
          </div>
        </div>
        <div className="mt-12 flex flex-col items-center justify-between gap-4 border-t border-[var(--color-border)] pt-8 md:flex-row">
          <p className="text-xs text-[var(--color-muted)]">
            &copy; {new Date().getFullYear()} NectaBee. All rights reserved.
          </p>
          <a href="#home" className="text-xs text-[var(--color-muted)] transition-colors hover:text-[var(--color-foreground)]">
            Back to top &uarr;
          </a>
        </div>
      </div>
    </footer>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "feat: add minimal footer with links and brand statement"
```

---

## Task 22: Assemble Homepage + JSON-LD

**Files:**
- Modify: `nectabee/app/page.tsx`

- [ ] **Step 1: Wire all sections into the homepage**

Replace `nectabee/app/page.tsx` with:

```tsx
import Header from "@/components/sections/Header";
import Hero from "@/components/sections/Hero";
import StorySection from "@/components/sections/StorySection";
import ProblemSection from "@/components/sections/ProblemSection";
import SolutionSection from "@/components/sections/SolutionSection";
import AuthoritySection from "@/components/sections/AuthoritySection";
import JourneySection from "@/components/sections/JourneySection";
import ApiarySection from "@/components/sections/ApiarySection";
import ProductSection from "@/components/sections/ProductSection";
import WhySection from "@/components/sections/WhySection";
import GiftingSection from "@/components/sections/GiftingSection";
import B2BSection from "@/components/sections/B2BSection";
import BeeEthicsSection from "@/components/sections/BeeEthicsSection";
import TraceabilitySection from "@/components/sections/TraceabilitySection";
import FAQSection from "@/components/sections/FAQSection";
import ContactSection from "@/components/sections/ContactSection";
import Footer from "@/components/sections/Footer";

const jsonLd = {
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      name: "NectaBee",
      url: "https://nectabee.com",
      email: "hello@nectabee.com",
      description:
        "Premium infused honey crafted with real botanicals, bee-first ethics, and gentle processing.",
    },
    {
      "@type": "WebSite",
      name: "NectaBee",
      url: "https://nectabee.com",
    },
    {
      "@type": "Product",
      name: "NectaBee Premium Honey",
      brand: { "@type": "Brand", name: "NectaBee" },
      description:
        "Premium honey from producer-managed apiaries with full batch traceability.",
      image: "https://nectabee.com/images/hero-honey.png",
      category: "Honey",
      offers: {
        "@type": "Offer",
        availability: "https://schema.org/InStock",
      },
    },
  ],
};

export default function HomePage() {
  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
      />
      <Header />
      <main>
        <Hero />
        <StorySection />
        <ProblemSection />
        <SolutionSection />
        <AuthoritySection />
        <JourneySection />
        <ApiarySection />
        <ProductSection />
        <WhySection />
        <GiftingSection />
        <B2BSection />
        <BeeEthicsSection />
        <TraceabilitySection />
        <FAQSection />
        <ContactSection />
      </main>
      <Footer />
    </>
  );
}
```

- [ ] **Step 2: Verify the complete page renders**

```bash
npm run dev
```

Open http://localhost:3000. Verify:
- All 17 sections render in correct wireframe order
- Smooth scroll works from header nav links
- Scroll-reveal animations trigger on scroll
- Mobile menu opens/closes correctly
- Page looks premium with cream/gold/black palette

- [ ] **Step 3: Commit**

```bash
git add -A
git commit -m "feat: assemble homepage with all 17 sections and JSON-LD schema"
```

---

## Task 23: Final Polish — robots.txt + favicon

**Files:**
- Create: `nectabee/public/robots.txt`
- Modify: `nectabee/app/layout.tsx` (add skip link for accessibility)

- [ ] **Step 1: Create robots.txt**

Create `nectabee/public/robots.txt`:

```
User-agent: *
Allow: /

Sitemap: https://nectabee.com/sitemap.xml
```

- [ ] **Step 2: Add skip-to-content link for accessibility**

In `nectabee/app/layout.tsx`, add a skip link as the first child inside `<body>`:

```tsx
<body>
  <a
    href="#home"
    className="sr-only focus:not-sr-only focus:fixed focus:left-4 focus:top-4 focus:z-[100] focus:rounded-lg focus:bg-[var(--color-primary)] focus:px-4 focus:py-2 focus:text-[var(--color-primary-foreground)]"
  >
    Skip to content
  </a>
  {children}
</body>
```

- [ ] **Step 3: Run production build to verify no errors**

```bash
cd "D:/Nectabee WEBSITE/nectabee"
npm run build
```

Expected: Build succeeds with no errors.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "feat: add robots.txt, accessibility skip link, verify production build"
```

---

## Self-Review Checklist

**1. Spec coverage:**
- [x] All 17 wireframe sections implemented in strict order
- [x] Design system: cream/gold/black palette, Playfair Display + Inter
- [x] Sticky header with blur-on-scroll
- [x] Smooth scroll anchor navigation
- [x] Scroll-reveal fade-in animations
- [x] Hover lift on cards
- [x] Authority section: 2 large + 4 small cards (hierarchy clear)
- [x] Hexagon grid for Bee Ethics
- [x] Horizontal step flow for Journey
- [x] Full-width apiary image with overlay
- [x] Split layout for Gifting (image left, content right)
- [x] B2B section: premium, understated tone
- [x] Contact form with mailto fallback
- [x] FAQ accordion
- [x] JSON-LD schema (Organization, WebSite, Product)
- [x] OpenGraph + Twitter card meta tags
- [x] Responsive design (mobile-first)
- [x] Accessibility (skip link, semantic HTML)

**2. Placeholder scan:** No TBD/TODO/implement-later found.

**3. Type consistency:** All component names, file paths, and import paths are consistent across tasks.
