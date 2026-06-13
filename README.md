# 🛒 E-Commerce Marketplace Application

A comprehensive, full-stack e-commerce marketplace built with **Spring Boot** and **React**. This project features a robust REST API, secure JWT authentication, Stripe payment processing, and a modern, responsive user interface.

### 🔗 Project Repositories
- **[Frontend Repository (React + Vite)](https://github.com/vrushabh-savani/ecom-frontend-react)**
- **[Backend Repository (Spring Boot)](https://github.com/vrushabh-savani/ecom-backend-springboot)**

---

## 🌟 Overview
This platform serves as a complete digital marketplace solution where users can browse products, manage their shopping carts, and securely complete purchases. Administrators have the power to manage inventory, oversee user roles, and categorize products seamlessly. 

The system utilizes a modern architecture: a **React-based Single Page Application (SPA)** that consumes a robust, scalable **Spring Boot RESTful API**, with data persisted in a **PostgreSQL** database.

## 🏗️ Architecture

The application follows a client-server architecture with a clear separation of concerns.

```mermaid
graph LR
    subgraph Frontend [React Application]
        UI[User Interface]
        State[Redux State Management]
        Axios[HTTP Client]
    end

    subgraph Backend [Spring Boot API]
        Controller[REST Controllers]
        Security[Spring Security & JWT]
        Service[Service Layer]
        Repo[Spring Data JPA]
    end
    
    subgraph Database [Storage]
        Postgres[(PostgreSQL)]
    end
    
    subgraph External APIs
        Stripe[Stripe Payment Gateway]
    end

    UI <--> State
    State <--> Axios
    Axios -- JSON over HTTPS --> Controller
    Controller <--> Security
    Controller <--> Service
    Service <--> Repo
    Repo <--> Postgres
    
    Service -- Process Payments --> Stripe
    Axios -- Tokenization --> Stripe
```

## ✨ Key Features
- **User Authentication & Authorization**: Secure login and registration using JWT (JSON Web Tokens). Role-based access control separates standard users from administrators.
- **Product Management**: Complete CRUD capabilities for products and categories (Admin functionality).
- **Shopping Cart**: Add to cart, adjust quantities, and remove items dynamically with real-time Redux state updates.
- **Order Processing**: Seamless checkout flow, secure address management, and persistent order history tracking.
- **Secure Payments**: End-to-end integration with Stripe for safe, PCI-compliant credit card processing.
- **Responsive UI**: Fully responsive layouts using Tailwind CSS alongside robust Material UI (MUI) components.

## 🛠️ Technology Stack

### Frontend
- **Framework**: React 19, Vite
- **Styling**: Tailwind CSS v4, Material UI (MUI), Emotion
- **State Management**: Redux Toolkit & React Redux
- **Routing**: React Router DOM
- **Forms & Validation**: React Hook Form
- **API Communication**: Axios
- **Payments**: Stripe React SDK (`@stripe/react-stripe-js`)
- **UI Utilities**: Swiper (Carousels), React Hot Toast (Notifications), React Icons

### Backend
- **Framework**: Spring Boot 3.5.5, Java 25
- **Security**: Spring Security, JWT (`io.jsonwebtoken`)
- **Database**: PostgreSQL, Spring Data JPA, Hibernate ORM
- **Payments**: Stripe Java SDK
- **API Documentation**: Springdoc OpenAPI (Swagger UI)
- **Utilities**: Lombok, ModelMapper

---

## 🚀 Local Development Setup

To run this full-stack application locally, you will need to clone both repositories and configure them to communicate.

### Prerequisites
- Node.js (v18+)
- Java (v25+)
- Maven
- PostgreSQL installed and running locally
- A Stripe Developer Account (for API keys)

### 1. Backend Setup

1. **Clone the backend repository:**
   ```bash
   git clone https://github.com/vrushabh-savani/ecom-backend-springboot.git
   cd ecom-backend-springboot
   ```

2. **Configure PostgreSQL:**
   Create a database named `marketplace` in Postgres.

3. **Environment Variables & Configuration:**
   Verify `src/main/resources/application.properties`. If using different credentials, update them:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/marketplace
   spring.datasource.username=admin
   spring.datasource.password=MyPass@567
   ```
   Set up your Stripe secret key as an environment variable or directly in the configuration (do not commit secret keys to GitHub):
   ```properties
   stripe.secret.key=sk_test_...your_secret_key_here
   ```

4. **Build and Run:**
   ```bash
   ./mvnw clean install
   ./mvnw spring-boot:run
   ```
   *The backend will run on `http://localhost:8080`. Interactive API documentation is available at `http://localhost:8080/swagger-ui.html`.*

### 2. Frontend Setup

1. **Clone the frontend repository:**
   ```bash
   git clone https://github.com/vrushabh-savani/ecom-frontend-react.git
   cd ecom-frontend-react
   ```

2. **Configure Environment Variables:**
   Create a `.env` file in the root directory and update it with your publishable Stripe key:
   ```env
   VITE_BACK_END_URL=http://localhost:8080
   VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...your_publishable_key_here
   VITE_FRONT_END_URL=http://localhost:5173
   ```

3. **Install Dependencies:**
   ```bash
   npm install
   ```

4. **Start the Development Server:**
   ```bash
   npm run dev
   ```
   *The frontend application will be accessible at `http://localhost:5173`.*

---

## 📬 Contact
Created by **Vrushabh Savani**
- **GitHub**: [vrushabh-savani](https://github.com/vrushabh-savani)
- **Email**: [vrushabhsavani123@gmail.com](mailto:vrushabhsavani123@gmail.com)
- **Portfolio**: [https://vrushabhsavani.netlify.app/](https://vrushabhsavani.netlify.app/)

Feel free to reach out if you have any questions or want to collaborate!
