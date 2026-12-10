# SEAPEDIA 🌊

SEAPEDIA is a web-based seafood marketplace designed to connect buyers, sellers, and delivery partners in one platform. The application provides a digital marketplace experience where users can explore seafood products and access features based on their account roles.

> **Project type:** Independent Project  
> **Role:** Full-Stack Developer  
> **Repository:** [hanifahnm89/seapedia_compfest](https://github.com/hanifahnm89/seapedia_compfest)

## Features

- **User Authentication** — Account authentication using JSON Web Tokens (JWT).
- **Role-Based Access Control** — Access is organized around four user roles: Admin, Seller, Buyer, and Driver.
- **Marketplace** — Product discovery and marketplace functionality.
- **Product Search** — Search for products in the marketplace.
- **Pagination** — Browse product listings in paginated results.
- **Database Integration** — Relational data management using PostgreSQL and Prisma ORM.

## Tech Stack

- **Next.js** — React framework for the web application.
- **React** — Component-based user interface.
- **TypeScript** — Static typing for maintainable application code.
- **Prisma ORM** — Database access and data modeling.
- **PostgreSQL** — Relational database.
- **JWT** — Token-based authentication.

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- PostgreSQL database

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/hanifahnm89/seapedia_compfest.git
   ```

2. Move into the project directory:

   ```bash
   cd seapedia_compfest
   ```

3. Install the dependencies:

   ```bash
   npm install
   ```

4. Configure the environment variables.

   Create a `.env` file in the project root and add the environment variables required by the application. Use the variable names and configuration expected by the project's Prisma schema and authentication implementation. Do not commit secret keys or database credentials.

5. Generate the Prisma Client if required by the project setup:

   ```bash
   npx prisma generate
   ```

6. Start the development server:

   ```bash
   npm run dev
   ```

7. Open [http://localhost:3000](http://localhost:3000) in your browser.

> **Note:** Database setup and migration commands depend on the Prisma schema and migration files included in this repository. Check the project's Prisma configuration before running migrations.

## Project Structure

The application follows a Next.js project structure. Main directories and files include:

```text
seapedia_compfest/
├── app/            # Next.js application routes and pages
├── prisma/         # Prisma schema and database-related files
├── public/         # Static assets
├── package.json    # Dependencies and scripts
└── README.md
```

The exact structure may evolve as the application develops.

## Development

To create a production build:

```bash
npm run build
```

To run the production build locally:

```bash
npm run start
```

## Author

**Hanifah Nur Mawaddah**  
Informatics Engineering Student  
Faculty of Computer Science, Universitas Brawijaya

- GitHub: [@hanifahnm89](https://github.com/hanifahnm89)

---

Developed as an independent full-stack web development project.
