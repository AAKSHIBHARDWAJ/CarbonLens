# CarbonLens 🌱

![Banner](image.png)

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-ISC-blue)
![Stars](https://img.shields.io/github/stars/AAKSHIBHARDWAJ/CarbonLens?style=social)

---

## Table of Contents

- [Project Description](#project-description)
- [Tech Stack](#tech-stack)
- [Visuals](#visuals)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Dataset](#dataset)
- [How it Works](#how-it-works)
- [Usage](#usage)
- [Contributing Guidelines](#contributing-guidelines)
- [Contact & LinkedIn](#contact--linkedin)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Project Description

**CarbonLens** is a full-stack web application that empowers businesses and individuals to calculate, analyze, and reduce their carbon footprint.  
It provides a seamless experience for tracking emissions from buildings, vehicles, and supply chains, and leverages AI (OpenAI GPT) to offer actionable sustainability recommendations.

**Key Features:**
- Carbon footprint calculator for buildings, vehicles, and supply chain products.
- User authentication and dashboard for tracking multiple businesses.
- AI-powered analysis and recommendations.
- Data visualization with interactive charts.
- Historical tracking and monthly emission reports.

**Use Cases:**
- Businesses aiming for sustainability and compliance.
- Individuals interested in tracking and reducing their carbon impact.
- Environmental consultants and researchers.

---

## Tech Stack

- **Backend:** Node.js, Express.js, Mongoose (MongoDB)
- **Frontend:** EJS templating, Bootstrap, Chart.js
- **Database:** MongoDB Atlas
- **Authentication:** Passport.js (Local Strategy)
- **AI/ML:** OpenAI GPT-3.5 Turbo API
- **Session Management:** connect-mongodb-session
- **Other Libraries:** dotenv, connect-flash, ejs-mate, method-override

---

## Visuals

> _All screenshots below are at 100% width for clarity._

### Login Page
<img src="image.png" alt="Login Page" width="100%" />

### Home Page
<img src="image-1.png" alt="Home Page" width="100%" />

### Data Input Form
<img src="image-2.png" alt="Data Input Form" width="100%" />

### All Businesses Dashboard
<img src="image-3.png" alt="All Businesses" width="100%" />

### Overview & AI Recommendations
<img src="image-4.png" alt="Overview" width="100%" />

### Chart Visualization
<img src="image-5.png" alt="Chart Visualization" width="100%" />

---

## Getting Started

### Prerequisites

- Node.js (v16+)
- MongoDB Atlas account
- OpenAI API Key (add to `.env`)

### Installation

```sh
git clone https://github.com/AAKSHIBHARDWAJ/CarbonLens.git
cd CarbonLens/backend
npm install
```

### Environment Setup

Create a `.env` file in `backend/`:

```
OPENAI_API_KEY=your_openai_api_key
```

### Running the Project

```sh
npm start
```
Visit [http://localhost:8080/login](http://localhost:8080/login) in your browser.

### Seeding the Database (Optional)

Uncomment the seed functions in `backend/index.js` to populate emission factors and footprint data.

---

## Project Structure

<details>
<summary>Click to expand folder structure</summary>

```
CarbonLens/
│
├── image.png
├── image-1.png
├── image-2.png
├── image-3.png
├── image-4.png
├── image-5.png
├── README.md
└── backend/
    ├── .env
    ├── .gitignore
    ├── index.js
    ├── middleware.js
    ├── netlify.toml
    ├── package.json
    ├── seedData.js
    ├── seedData2.js
    ├── models/
    │   ├── BusinessDatabase.js
    │   ├── EmissionFactor.js
    │   ├── FootprintDb.js
    │   ├── ResultHistoryDb.js
    │   ├── User.js
    │   ├── VehicleDb.js
    │   └── util/
    │       └── session.js
    ├── public/
    │   ├── images/
    │   └── styles/
    ├── routes/
    │   ├── authroutes.js
    │   ├── gpt.js
    │   └── homeroutes.js
    ├── views/
    │   ├── AiChatbot/
    │   ├── auth/
    │   ├── dashResult/
    │   ├── homePage/
    │   ├── layout/
    │   ├── loader/
    │   ├── partials/
    │   └── Visualization/
```
</details>

- **models/**: Mongoose schemas for business, user, emissions, etc.
- **routes/**: Express route handlers for authentication, home, and AI.
- **views/**: EJS templates for UI pages.
- **public/**: Static assets (CSS, images).
- **seedData.js**: Scripts to seed emission factors and footprint data.

---

## Dataset

- **Emission Factors:** Sourced from public environmental databases, stored in `backend/models/EmissionFactor.js`.
- **Business & Vehicle Data:** User-inputted, stored in MongoDB.
- **Licensing:** All emission factor data used is for demonstration and educational purposes.

---

## How it Works

1. **User Registration/Login:** Secure authentication via Passport.js (`backend/routes/authroutes.js`).
2. **Business Setup:** Users add business details and select emission sources.
3. **Data Input:** Forms for building, vehicle, and supply chain emissions.
4. **Calculation:** Emissions are calculated using factors from the database (`backend/routes/homeroutes.js`).
5. **AI Analysis:** Data sent to OpenAI GPT for analysis and recommendations (`backend/routes/gpt.js`).
6. **Visualization:** Results displayed with interactive charts (Chart.js).
7. **History:** Monthly and historical emission tracking.

---

## Usage

### Example Scenario

1. **Register/Login**
2. **Add Business Details**
3. **Input Building & Vehicle Data**
4. **View Carbon Emission Results**
5. **Ask AI Assistant for Recommendations**

**Input Example:**
```text
Electricity: 1000 kWh
Diesel: 500 litres
```

**Output Example:**
```text
Your Carbon emission is: 2.3 tonnes
AI Recommendations: Implement energy-efficient technologies...
```

---

## Contributing Guidelines

We welcome contributions! Please follow these steps:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature-name`).
3. Commit your changes.
4. Submit a pull request.


---

## Contact & LinkedIn

- **Developer:** [Aakshi Bhardwaj](https://www.linkedin.com/in/aakshi-bhardwaj/)
- **GitHub:** [AAKSHIBHARDWAJ/CarbonLens](https://github.com/AAKSHIBHARDWAJ/CarbonLens)

---

## License

This project is licensed under the ISC License.  
See the [backend/package.json](backend/package.json) for details.

---

## Acknowledgments

- OpenAI for GPT API
- Bootstrap & Chart.js for UI components
- MongoDB Atlas for cloud database
- All contributors and testers

---

> _For more details, see the source code and documentation in this repository._