# Pointer Landing Page

A modern, responsive landing page for Pointer - an AI-powered development platform that accelerates your workflow with intelligent AI agents.

## Overview

Pointer is a cutting-edge development platform that empowers developers with AI agents for real-time code assistance, intelligent reviews, seamless integrations, and instant deployment capabilities.

## Features

- **AI-Powered Code Reviews**: Get real-time, smart suggestions for cleaner code
- **Real-time Coding Previews**: Chat, collaborate, and instantly preview changes together
- **One-click Integrations**: Easily connect your workflow with popular dev tools
- **Flexible MCP Connectivity**: Effortlessly manage and configure MCP server access
- **Parallel Coding Agents**: Solve complex problems faster with multiple AI agents
- **Easy Deployment**: Go from code to live deployment on Vercel instantly

## Preview

![Pointer Landing Page](./public/pointer-landing-page.png)

## Demo

Visit the live demo at: [https://pointer-landing-page.bjornleonhenry.com](https://pointer-landing-page.bjornleonhenry.com)

## Tech Stack

- **Framework**: Next.js 15.2.4
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI primitives
- **Icons**: Lucide React
- **Animations**: Framer Motion
- **Analytics**: Vercel Analytics

## Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm (preferred) or npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/bjornleonhenry/pointer-landing-page.git
cd pointer-landing-page
```

2. Install dependencies:
```bash
pnpm install
```

3. Start the development server:
```bash
pnpm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

### Build for Production

```bash
pnpm run build
pnpm run start
```

## Project Structure

```
pointer-landing-page/
├── app/                    # Next.js app directory
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout component
│   └── page.tsx           # Main landing page
├── components/            # React components
│   ├── bento/            # Bento grid components
│   ├── ui/               # Reusable UI components
│   └── ...               # Feature-specific components
├── hooks/                # Custom React hooks
├── lib/                  # Utility functions
├── public/               # Static assets
│   ├── images/          # Image assets
│   └── logos/           # Logo assets
└── styles/              # Additional stylesheets
```

## Features Breakdown

### Hero Section
- Compelling headline and value proposition
- Animated background with grid pattern
- Clear call-to-action button

### Bento Grid
- Six feature cards showcasing platform capabilities
- Interactive illustrations for each feature
- Responsive grid layout

### Pricing Section
- Three-tier pricing structure (Free, Pro, Ultra)
- Annual/monthly toggle
- Feature comparison with checkmarks

### Testimonials
- Social proof from industry leaders
- Grid layout with avatar images
- Large testimonial highlight

### FAQ Section
- Common questions and answers
- Collapsible accordion interface

## Deployment

This project is optimized for deployment on Vercel:

1. Connect your GitHub repository to Vercel
2. Configure environment variables if needed
3. Deploy with automatic builds on push

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Author

**Bjorn Leon Henry (bjornleonhenry)**
- GitHub: [@bjornleonhenry](https://github.com/bjornleonhenry)
- Website: [bjornleonhenry.com](https://bjornleonhenry.com)

---

Built with ❤️ using Next.js and modern web technologies.
