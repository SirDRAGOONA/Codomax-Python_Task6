# Codomax-Python_Task6

# Personal Portfolio

A personal developer portfolio showcasing my background, technical skills, projects, and professional experience.

**Live Website:** https://portfolio-sushit-portfolio.vercel.app/

**Repository:** https://github.com/Sushit-prog/portfolio

---

## Overview

This portfolio serves as a central place to present my technical work, development experience, and projects.

It is designed to provide visitors with a clear overview of my profile, technical interests, and selected work.

## Architecture

The project follows a modular structure that separates application resources, reusable logic, scripts, and configuration.

```text
portfolio/
│
├── artifacts/          # Project artifacts and resources
│
├── attached_assets/    # Static assets used by the application
│
├── lib/                # Reusable libraries and application logic
│
├── scripts/            # Development and utility scripts
│
├── package.json        # Project dependencies and scripts
├── pnpm-lock.yaml      # Dependency lockfile
├── tsconfig.json       # TypeScript configuration
├── tsconfig.base.json  # Base TypeScript configuration
├── vercel.json         # Vercel deployment configuration
├── .nvmrc              # Node.js version configuration
├── .gitignore          # Git ignored files
└── README.md           # Project documentation
```

## Architecture Overview

The project is organised into the following main areas:

- **Assets:** Stores static resources required by the portfolio.
- **Libraries:** Contains reusable code and shared application logic.
- **Scripts:** Holds utility scripts used during development or project maintenance.
- **Configuration:** Defines dependencies, TypeScript settings, Node.js version, and deployment configuration.

This structure helps keep the project organised and easier to maintain.

## Technology Stack

- **TypeScript** – Application development and type safety.
- **Node.js** – JavaScript runtime environment.
- **pnpm** – Package management.
- **Vercel** – Hosting and deployment.
- **Git & GitHub** – Version control and source code management.

## Getting Started

### Prerequisites

- Node.js
- pnpm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/Sushit-prog/portfolio.git
```

Navigate to the project directory:

```bash
cd portfolio
```

Install dependencies:

```bash
pnpm install
```

### Run Locally

Start the development server:

```bash
pnpm dev
```

Open the local URL displayed in your terminal.

### Production Build

```bash
pnpm build
```

Use the production build command to prepare the application for deployment.

## Deployment

The portfolio is deployed using Vercel.

The repository includes a `vercel.json` configuration file for deployment settings.

Live URL: https://portfolio-sushit-portfolio.vercel.app/

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Developed by Sushit Lal Pakrashy**

GitHub: https://github.com/Sushit-prog
