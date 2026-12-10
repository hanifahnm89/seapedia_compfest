# SEAPEDIA — Multi-Role Marketplace Platform

SEAPEDIA is a web-based e-commerce marketplace application designed to connect buyers, sellers, administrators, and delivery partners within a single platform. The application provides a role-based system that enables users to access marketplace features according to their respective roles.

## ✨ Key Features

- **Multi-Role Access:** Supports four user roles: Admin, Seller, Buyer, and Driver.
- **User Authentication:** Implements JWT-based authentication to manage user access.
- **Role-Based Authorization:** Provides access control based on user roles and permissions.
- **Product Management:** Supports marketplace product-related operations.
- **Product Search:** Enables users to search for products within the marketplace.
- **Pagination:** Organizes product listings into manageable pages.
- **Database Integration:** Uses Prisma ORM and PostgreSQL for data management and database operations.

## 🛠️ Tech Stack

| Technology | Description |
|---|---|
| Next.js | React framework for web application development |
| React | Component-based user interface development |
| TypeScript | Static typing for maintainable code |
| Prisma ORM | Database access and data modeling |
| PostgreSQL | Relational database management |
| JWT | Token-based authentication |

## 📁 Project Structure

```text
seapedia_compfest/
├── app/             # Application routes and pages
├── components/      # Reusable UI components
├── features/
│   └── auth/        # Authentication functionality
├── hooks/           # Reusable React hooks
├── lib/             # Shared utilities and libraries
├── prisma/          # Prisma schema and database resources
├── public/          # Static assets
├── types/           # TypeScript type definitions
├── package.json     # Project dependencies and scripts
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- PostgreSQL

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/hanifahnm89/seapedia_compfest.git
   ```

2. Navigate to the project directory:

   ```bash
   cd seapedia_compfest
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Configure the environment variables by creating a `.env` file in the project root. Add the required database connection and authentication configurations according to the application setup.

5. Generate Prisma Client:

   ```bash
   npx prisma generate
   ```

6. Set up the database using the migration configuration provided in the project.

7. Run the development server:

   ```bash
   npm run dev
   ```

8. Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the application for production |
| `npm run start` | Runs the production application |
| `npm run lint` | Runs code linting checks |

## 👩‍💻 Author

**Hanifah Nur Mawaddah**

Informatics Engineering Student  
Faculty of Computer Science, Universitas Brawijaya

- GitHub: [@hanifahnm89](https://github.com/hanifahnm89)

---

Developed as an independent full-stack web development project.
