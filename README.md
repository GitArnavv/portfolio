# Arnav Anand — Developer Portfolio

Personal portfolio website for **Arnav Anand**, a Computer Science and Engineering undergraduate (B.E. CSE — Data Science, SJB Institute of Technology, Bengaluru) focused on **Java backend development, Spring Boot, distributed systems, and cloud-native engineering**.

Built as a fast, zero-dependency single-page static site (`index.html`) with dark/light theming, interactive UI micro-interactions, featured engineering case studies, and built-in PDF/ATS resume exports.

---

## Repository Structure

```text
portfolio/
├── index.html               # Complete single-page portfolio (HTML5, embedded CSS & vanilla JS)
├── arnav-photo.jpg          # Profile headshot rendered in the hero profile card
└── Arnav_Anand_Resume.pdf   # Downloadable PDF resume linked in the Resume & Footer sections
```

---

## Sections Overview

| Section | Anchor | Highlights |
| --- | --- | --- |
| **Hero & Profile Card** | `#top` | Availability status badge, animated typed role line, primary CTAs, and `backend-profile.json` card with circular avatar, code-style bio, and academic/stack metrics. |
| **About** | `#about` | Engineering background, core principles (`Clear boundaries`, `Failure aware`, `Measurable quality`), and direct availability/contact summary. |
| **Stack** | `#stack` | Curated skills grouped across 5 domains: Backend (Java/Spring), Data (PostgreSQL, MySQL, Redis, OpenSearch), Distributed Systems (Kafka, RabbitMQ), Cloud/DevOps (AWS, Docker, Kubernetes, CI/CD, Terraform), and Quality/Security. |
| **Systems** | `#systems` | Selected engineering projects with problem summaries, tech stacks, and direct repository links. |
| **Resume** | `#resume` | One-click PDF download (`Arnav_Anand_Resume.pdf`), client-side ATS-friendly plain-text export (`Arnav_Anand_Resume_ATS.txt`), clipboard email copy, and a structured resume snapshot. |
| **Education** | `#education` | Academic timeline covering B.E. CSE (Data Science) at SJBIT Bengaluru, Class XII (CBSE), and Class X (ICSE). |
| **Contact** | `#contact` | Direct links for email, phone, GitHub, and LinkedIn. |

---

## Featured Systems (`#systems`)

1. **[Operations Agent](https://github.com/GitArnavv/Operations-Agent)** (`AIOps Platform`)
   - Autonomous operational intelligence and SLA forecasting platform for Indian enterprise supply chains, powered by **Spring Boot**, **Java 21**, **Gemini Flash**, **Docker**, and **GitHub Actions** with human-in-the-loop guardrails.
2. **[PayPilot AI Checkout Optimizer](https://github.com/GitArnavv/paypilot-ai-checkout-optimizer)** (`Agentic Commerce`)
   - Full-stack checkout personalization engine ranking payment methods with explainable scoring, idempotent webhooks, Razorpay test mode, and merchant GMV analytics (**TypeScript**, **Prisma**, **Razorpay API**, **REST**).
3. **[Full-Stack URL Shortener](https://github.com/GitArnavv/url-shortener)** (`Full-Stack API`)
   - Modular URL shortening application pairing a **Java 21** backend API with **JWT** authentication and a **Node.js** web client, backed by **PostgreSQL** and **Docker**.

---

## Key Features & Design Details

- **Zero Build Step**: Pure HTML5, CSS3, and vanilla JavaScript with no bundler or framework runtime required (uses `JetBrains Mono` from Google Fonts with system monospace fallbacks).
- **Dark & Light Themes**: Respects `prefers-color-scheme` on first load and persists user selection in `localStorage` (`portfolio-theme`).
- **Interactive Motion**:
  - Top scroll progress indicator
  - `IntersectionObserver` scroll-reveal transitions
  - Mouse-tracking radial glow on profile and skill cards
  - 3D perspective tilt on project cards and magnetic hover states on buttons
  - Custom pointer cursor on fine-pointer devices (`pointer: fine`)
- **Client-Side ATS Resume Export**: Generates and downloads `Arnav_Anand_Resume_ATS.txt` dynamically via a browser `Blob` without needing a backend endpoint.
- **Accessibility & Responsiveness**: Includes a skip-to-content link, semantic landmarks, mobile navigation drawer, and full `prefers-reduced-motion: reduce` support.

---

## Running Locally

Since the site has no build dependencies, you can serve the directory with any static HTTP server:

```bash
# Using Python
python -m http.server 8080

# Or using Node.js (npx serve)
npx serve -p 8080 .
```

Then open `http://localhost:8080` in your browser.

---

## Deploying with GitHub Pages

1. Open **Settings → Pages** in the `GitArnavv/portfolio` repository.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then click **Save**.
4. GitHub Pages will serve `index.html` automatically at `https://gitarnavv.github.io/portfolio/`.

---

## Customization

- **Update Resume PDF**: Replace `Arnav_Anand_Resume.pdf` in the root directory (keep the same filename or update the two `href="./Arnav_Anand_Resume.pdf"` links in `index.html`).
- **Update ATS Text Export**: Edit the `resumeText` template string inside the `<script>` block at the bottom of `index.html`.
- **Update Profile Photo**: Replace `arnav-photo.jpg` in the root directory.

---

## Contact

- **Email**: [808arnav@gmail.com](mailto:808arnav@gmail.com)
- **GitHub**: [github.com/GitArnavv](https://github.com/GitArnavv)
- **LinkedIn**: [linkedin.com/in/anandarnav](https://linkedin.com/in/anandarnav)
