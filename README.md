<a id="readme-top"></a>

<div align="center">

# Driveo

A multi-tenant SaaS platform for car rental agencies.

**A team project**

</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About the Project</a></li>
    <li><a href="#built-with">Built With</a></li>
    <li><a href="#key-features">Key Features</a></li>
    <li><a href="#architecture">Architecture</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#source-code">Source Code</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

## About the Project

Driveo helps car rental agencies manage their daily operations in one place, from reservations and fleet follow-up to contracts and finance. A separate administration panel is used to manage the platform itself. Multi-tenant means that a single application serves many agencies while keeping their data separate.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Built With

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, Tailwind CSS |
| Backend | NestJS, TypeScript |
| Data | Supabase (PostgreSQL) |
| Tooling | Turborepo, Docker Compose |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Key Features

- **Bookings:** reservations, vehicle availability, check-in and check-out
- **Fleet management:** vehicles, maintenance, insurance, fines and incidents
- **Client management:** client records and documents
- **Contracts and finance:** rental contracts, deposits, pricing and reports
- **Access control:** members, roles and permissions for each agency
- **Platform administration:** agencies, subscriptions and analytics

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Architecture

```mermaid
flowchart LR
    A[Agency web app<br/>Next.js] --> C[REST API<br/>NestJS]
    B[Admin panel<br/>Next.js] --> C
    C --> D[(Supabase<br/>PostgreSQL, Auth, Storage)]
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

- [ ] AI-assisted data import (in progress)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Source Code

The source code is private. This repository presents an overview of the project and does not include installation instructions or a license to reuse it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

Salah Eddine Rachik - [GitHub](https://github.com/SalahEddine-Ra)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
