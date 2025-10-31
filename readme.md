# AI-BPMS Website

## Overview
Public-facing website for the AI-powered Business Process Management System. This module provides marketing pages, documentation, and user onboarding for the BPMS platform.

## Technology Stack
- **Framework**: Next.js 14 (App Router with static export)
- **Language**: TypeScript
- **Styling**: Tailwind CSS + Tailwind UI components
- **Content**: MDX for documentation (Markdown + React components)
- **Animation**: Framer Motion for smooth interactions
- **Icons**: Lucide React (consistent with client app)
- **Forms**: React Hook Form for contact and demo request forms
- **Analytics**: Vercel Analytics or Google Analytics
- **Deployment**: Vercel (recommended) or Netlify for static hosting

## Features
- **Landing Page**: Product overview with key features and compelling CTAs
- **Feature Showcase**: Detailed BPMS capabilities with interactive demos
- **Documentation Hub**: Getting started guides, API docs, and tutorials (MDX)
- **Pricing Plans**: Subscription tiers and enterprise options
- **Use Cases**: Industry-specific examples and case studies
- **Blog/News**: Thought leadership, product updates, and tutorials
- **Contact & Support**: Help center, contact forms, and demo booking
- **Search**: Full-text search across documentation
- **Multi-theme**: Dark/light mode support
- **SEO Optimized**: Meta tags, sitemaps, and structured data

## Structure
```
website/
├── app/                    # Next.js App Router pages
│   ├── (marketing)/       # Marketing pages group
│   │   ├── page.tsx       # Landing page
│   │   ├── features/      # Feature showcase
│   │   ├── pricing/       # Pricing plans
│   │   ├── use-cases/     # Industry examples
│   │   └── contact/       # Contact forms
│   ├── docs/              # Documentation section
│   │   ├── page.tsx       # Docs homepage
│   │   ├── getting-started/ # Setup guides
│   │   ├── api/           # API documentation
│   │   └── tutorials/     # Step-by-step guides
│   ├── blog/              # Blog/news section
│   │   ├── page.tsx       # Blog listing
│   │   └── [slug]/        # Individual blog posts
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── loading.tsx        # Loading UI
├── components/            # Reusable UI components
│   ├── ui/               # Base UI components
│   ├── marketing/        # Marketing-specific components
│   ├── docs/             # Documentation components
│   ├── forms/            # Contact and demo forms
│   └── layout/           # Navigation and footer
├── content/              # MDX content files
│   ├── docs/             # Documentation content
│   ├── blog/             # Blog posts
│   └── use-cases/        # Case study content
├── lib/                  # Utilities and configuration
├── public/               # Static assets (images, icons, etc.)
└── styles/               # Additional CSS files
```

## Development Setup
```bash
# Prerequisites
node --version  # Requires Node.js 18+
npm --version   # or yarn/pnpm

# Create Next.js project
npx create-next-app@latest ai-bpms-website --typescript --tailwind --eslint --app
cd ai-bpms-website

# Additional dependencies
npm install @next/mdx @mdx-js/loader @mdx-js/react
npm install framer-motion lucide-react react-hook-form
npm install @tailwindcss/typography @tailwindcss/forms
npm install next-themes next-sitemap
npm install -D @types/node @types/react @types/react-dom

# Development server
npm run dev  # Starts on http://localhost:3000

# Build for production (static export)
npm run build
npm run export  # Generates static files in 'out' directory
```

## Configuration Files
- **next.config.js**: Next.js configuration with static export
- **tailwind.config.js**: Tailwind CSS configuration
- **mdx-components.tsx**: MDX component mappings
- **tsconfig.json**: TypeScript configuration
- **.env.local**: Environment variables

## Content Management
- **MDX Integration**: Write documentation in Markdown with React components
- **Static Content**: Blog posts and documentation stored as files
- **Image Optimization**: Next.js automatic image optimization
- **SEO**: Built-in meta tag management and sitemap generation

## Key Features Implementation
- **Responsive Design**: Mobile-first Tailwind CSS approach
- **Performance**: Static site generation with optimal loading
- **SEO**: Server-side rendering with meta tag optimization
- **Accessibility**: WCAG compliant components
- **Analytics**: Integrated tracking for marketing insights
- **Lead Generation**: Contact forms with validation and submission handling

## Performance Goals
- **Page Load Speed**: < 1.5 seconds first contentful paint
- **SEO Score**: 95+ Lighthouse SEO score
- **Accessibility**: WCAG 2.1 AA compliance
- **Core Web Vitals**: Excellent scores across all metrics
- **Mobile Performance**: Optimized for mobile-first experience
- **Static Delivery**: CDN-optimized static file serving

## AI Code Generation Benefits
- **Next.js Patterns**: Extensive AI training data for Next.js components
- **TypeScript Integration**: Strong typing improves AI code accuracy
- **Component Structure**: Predictable patterns for AI understanding
- **Tailwind CSS**: Utility-first classes that AI generates reliably
- **Standard Conventions**: Well-established Next.js file organization

## Deployment Strategy
- **Static Export**: Generate static HTML/CSS/JS files
- **CDN Delivery**: Fast global content delivery
- **Vercel Integration**: Seamless deployment with Git integration
- **Custom Domain**: Professional branding with custom domain setup
- **SSL/Security**: Automatic HTTPS and security headers

## Status
🚧 **Planning Phase** - Ready for Next.js project initialization and development