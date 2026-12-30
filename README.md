# Rukayat Fashina | Product Designer

[Portfolio](https://rukayatfashina.vercel.app/) · [Résumé](https://drive.google.com/file/d/1kuw9jXdckvqzUZtb_U2HKM_cvzaQulW5/view?usp=sharing) · [Behance](https://www.behance.net/fashinarukayat) · [LinkedIn](https://www.linkedin.com/in/fashina-rukayat/) · [Email](mailto:fashinarukayat1@gmail.com)

Hi, I’m Rukayat, a product and UI/UX designer based in Lagos, Nigeria. I design mobile apps and web experiences. I’m especially interested in the moments when someone needs to make a decision, whether that’s checking if a product is genuine or figuring out what to do next in a hostel application.

I studied Computer Science at Yaba College of Technology (YABATECH). I started with web development, then learned to map user flows and build prototypes during a product design bootcamp. My experience with HTML, CSS and JavaScript still shapes how I design, especially when I’m thinking through how a layout should adapt to a smaller screen or how a component should respond to a tap.

I’m open to **product design roles, UI/UX internships and collaborative projects**. [Get in touch](mailto:fashinarukayat1@gmail.com) if you’d like to work together.

## Selected projects

### [Lumora](https://rukayatfashina.vercel.app/lumora/) · Product verification

**Product Designer, consumer mobile app · February–March 2026**

Our team placed **second in a hackathon** with Lumora, a concept for helping people check whether a product is genuine. I designed the consumer side of the experience. People can scan a QR code or enter a code manually, review the result and report a concern.

<p align="center">
  <img src="public/481b4bde71db7510.png" width="21%" alt="Lumora home screen with verification options and recent activity">
  <img src="public/ba34386296fa38ee.png" width="21%" alt="QR code scanner">
  <img src="public/1b40b151ba289861.png" width="21%" alt="Manual product code entry">
  <img src="public/cd45e9979b171c0f.png" width="21%" alt="Verification result showing a genuine product">
</p>

[Explore all seven screens](https://rukayatfashina.vercel.app/lumora/#screens) · [Try the Figma prototype](https://www.figma.com/proto/bwz4ETAMbLcRnin7YhNnE7/Lumora-Verify?page-id=61%3A1348&node-id=213-3637&scaling=scale-down&content-scaling=fixed)

### [Compssa Hostel Hub](https://rukayatfashina.vercel.app/compssa-hostel-hub/) · Student housing

**UI/UX Designer, desktop web app · September–October 2026**

I designed both sides of the hostel allocation process. Students need to submit documents, manage roommate requests and follow their application. Administrators need to review applications, verify documents and manage allocations. I mapped those tasks into separate user flows, then created wireframes and high-fidelity screens for the student portal and admin dashboard.

[View the student and admin screens](https://rukayatfashina.vercel.app/compssa-hostel-hub/#screens) · [Preview in Figma](https://www.figma.com/proto/UcnTB1d9kkgZTcoDuPZkfX/Compssa-Hostel-Hub?page-id=0%3A1&node-id=11-2020&scaling=scale-down&content-scaling=fixed)

### [WildWays](https://rukayatfashina.vercel.app/wildways/) · Travel and adventure

**UI designer, group capstone · 2025**

WildWays was my first Figma project. I helped design a responsive landing page where visitors could search for trips and explore destinations. I’ve kept the original desktop and mobile screens in my portfolio. Looking back, I’d revisit the visual hierarchy and make the spacing and icons more consistent.

[See the original designs](https://rukayatfashina.vercel.app/wildways/#screens) · [Open the Figma prototype](https://www.figma.com/proto/HVkjiHzz8SksAgUdBgR5lG/Travel-and-Adventure?page-id=77%3A1665&node-id=120-1696&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=77%3A2606)

## Other collaborations

During the AI Accelerator Innovation Bootcamp in 2026, I worked on two team projects.

- **Dotiwatt** connects waste producers and collectors with companies that turn waste into energy. I worked on the brand identity and helped pitch the marketplace.
- **Haquawave** uses an address and a photo to assess flood risk at a location. I worked on the branding and reviewed the team’s screens, giving feedback on colour, layout and ease of use.

## How I work

I use **FigJam** to map user flows and **Figma** to turn wireframes into components, interfaces and interactive prototypes. I also explore ideas with ChatGPT, Claude and Google Stitch, then refine the typography, spacing and interactions in Figma. One question I’m exploring in [AI product design](https://rukayatfashina.vercel.app/ai-product-design/) is how much an interface should explain about an AI-generated result so people can decide whether to trust it.

## About this repository

This repository contains my [portfolio website](https://rukayatfashina.vercel.app/), which I designed in Figma. It’s built with Astro and deployed on Vercel. The site supports light and dark themes, serves Inter and Manrope locally and includes project galleries that visitors can browse without a Figma account.

### Run locally

Use Node.js 24 and npm. No credentials or environment variables are required.

```sh
npm ci
npm run dev -- --background
npm run dev -- status
```

Stop the development server with `npm run dev -- stop`. To check the production build, run `npm run build` followed by `npm run preview`. Vercel serves the generated `dist/` directory.

### Project structure

- [`src/content.ts`](src/content.ts) holds project descriptions, screen order, timelines and contact links.
- [`src/pages/`](src/pages/) contains the pages. The three featured projects share `[project].astro`.
- [`src/components/`](src/components/) contains the shared layout, navigation, project previews and buttons.
- [`src/styles/`](src/styles/) contains the site styles, and [`public/`](public/) holds images and icons.
