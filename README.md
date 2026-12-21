# Clothing Websites – Demo Collection

A centralized repository of independent website demos for clothing brands, boutiques, fashion stores, and apparel businesses.

## 📌 Project Overview

This repository contains multiple website demos created for clothing and apparel clients. Each client website is maintained in its own independent folder and built as a standalone static HTML project, making it easy to develop, preview, and deploy individually.

## 🌐 Live Website Demos

| Website | Location | Live Demo |
|---|---|---|
| Kalakruti Boutique | Surat | [https://kalakruti-boutique.vercel.app/](https://kalakruti-boutique.vercel.app/) |

## 📁 Repository Structure

```text
clothing-webs/
├── README.md
└── kalakruti-boutique-surat/
    └── index.html
```

## 🛠️ Technology Stack

- **HTML5** – page structure and content
- **CSS3** – styling and responsive layout
- **JavaScript** – interactive behavior
- **Vercel** – deployment and hosting
- **GitHub** – version control and source management

## 🚀 Deployment Architecture

- One centralized GitHub repository hosts all demo websites.
- Each client website resides in a separate directory within the repository.
- Each directory is deployed as an independent Vercel project.
- The Vercel **Root Directory** is configured separately for each project to point to the corresponding client folder.
- Each website receives its own deployment URL.

## ➕ Adding New Website Demos

1. Create a new client folder in the repository (for example, `client-name-city/`).
2. Add the website's `index.html` and any required assets to that folder.
3. Commit and push the changes to the centralized repository.
4. Create a new project in Vercel for the website.
5. Set the Vercel **Root Directory** to the corresponding client folder.
6. Deploy and verify the live URL, then add it to the **Live Website Demos** table above.

## 🎯 Project Purpose

This collection serves as a portfolio and demonstration platform for presenting customized website concepts to prospective clothing and boutique clients.
