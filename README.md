# 🌸 TwistNBloom – AI-Powered E-Commerce Platform

A full-stack e-commerce platform for discovering and purchasing handcrafted floral products, featuring **AI-powered semantic search, personalized product recommendations, secure authentication, online payments and an administrative dashboard.**

Built using **React.js, Node.js, Express.js, MongoDB, Groq API, Jina Embeddings, Cloudinary and Cashfree**, the platform combines modern web development with AI-powered product discovery and personalized shopping experiences.

---

## 🌐 Live Application

- **Website:** https://www.twistnbloom.co.in/
- **Backend API:** https://twistnbloom-backend.vercel.app/
- **GitHub:** https://github.com/SreeshanthM62/COMMERCE

---

## ✨ Key Features

### 🛍️ Customer Features
- User registration and login with JWT authentication.
- Browse products across different categories.
- Product details and product discovery.
- Shopping cart and wishlist management.
- Personalized product recommendations.
- Natural-language semantic product search.
- Order placement and order history.
- Cashfree online payment and Cash on Delivery.
- User profile management.
- Responsive user interface.

### 🤖 AI-Powered Semantic Search
- Natural-language product search using Jina Embeddings.
- LLM-based product metadata generation.
- Semantic similarity using cosine similarity.
- Keyword-based relevance matching.
- Hybrid ranking to retrieve relevant products.

### 🎯 Personalized Recommendations
- Track user interactions with products.
- Capture clicks, product views, wishlist additions, cart actions and purchases.
- Assign preference scores based on user interactions.
- Generate product recommendations using cosine similarity.

### 💳 Payment Integration
- Cashfree payment gateway integration.
- Payment session creation.
- Server-side payment verification.
- Webhook-based payment status updates.
- Failed, pending and expired payment handling.
- Payment retry support.
- Idempotent payment processing.

### ⚙️ Admin Dashboard
- Separate administrative interface.
- Admin authentication.
- Add and remove products.
- Upload multiple product images.
- View and manage product catalogues.
- Manage customer orders.
- Cloudinary-based image storage.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| AI Integration | Groq API |
| Embeddings | Jina Embeddings |
| Search | Cosine Similarity, Hybrid Ranking |
| Recommendations | Interaction-Based Filtering |
| Image Storage | Cloudinary |
| Payments | Cashfree Payment Gateway |
| API Communication | Axios, REST APIs |
| Additional Tools | Multer, node-cron, Git, GitHub |

---

## 🏗️ System Architecture

```text id="5q4a2m"
                 React Frontend
                       |
                       v
                Express Backend
                  (Node.js)
                       |
          +------------+-------------+
          |            |             |
          v            v             v
      MongoDB       AI / Search   Cloudinary
          |         Groq + Jina   Image Storage
          |            |
          |            v
          |       Semantic Search
          |       Recommendations
          |
          v
     Users / Products
     Cart / Wishlist
     Orders / Interactions
          |
          v
     Cashfree Gateway
          |
          v
    Payment Verification
       + Webhooks
          |
          v
     Order Status Update

           Separate Admin Panel
                    |
                    v
             Express Backend
                    |
                    v
           Product & Order Management
```

---

## 🧠 AI-Powered Semantic Search

The platform implements hybrid search by combining semantic similarity and keyword matching.

### Search Workflow

1. Product information is enriched with structured metadata using an LLM through the Groq API.
2. Product descriptions, tags, occasions, styles and search keywords are combined into searchable text.
3. Jina Embeddings converts product information into 768-dimensional vector representations.
4. The user's natural-language query is converted into an embedding using the same embedding model.
5. Cosine similarity measures the relevance between the query vector and product vectors.
6. Keyword matching provides additional relevance scoring.
7. A hybrid score ranks products before returning results to the frontend.

### Hybrid Ranking Formula

```text id="1p4tq7"
Final Score =
    0.8 × Semantic Similarity
  + 0.2 × Keyword Score
```

This allows users to search using descriptive queries instead of relying only on exact product names.

**Example queries:**
- Romantic pink flowers for anniversary.
- Luxury bouquet for a wedding.
- Small flower gift.
- Blue decorative flower pot.

---

## 🎯 Personalized Recommendation System

The recommendation engine uses user-product interactions to understand shopping preferences.

### Interaction Scoring

| User Interaction | Preference Score |
|---|---:|
| Product Click | 1 |
| 10-Second Product View | 2 |
| Wishlist Addition | 3 |
| Add to Cart | 4 |
| Purchase | 5 |

### Recommendation Workflow

1. Capture interactions between users and products.
2. Assign preference scores to each interaction.
3. Maintain user-product interaction vectors.
4. Compare product interaction patterns using cosine similarity.
5. Retrieve the most similar products.
6. Display relevant recommendations to customers.

This approach helps personalize product discovery based on observed shopping behaviour.

---

## 💳 Payment Processing Workflow

The application supports both Cash on Delivery and online payments through Cashfree.

```text id="9j81k3"
             Customer Places Order
                      |
                +-----+-----+
                |           |
                v           v
              COD        Cashfree
                |           |
                v           v
           Save Order   Create Payment
                            Session
                              |
                              v
                         Customer Pays
                              |
                              v
                         Cashfree Webhook
                              |
                              v
                       Verify Payment
                              |
                              v
                     Validate Order Amount
                              |
                              v
                       Update Order
                              |
                              v
                       Mark as PAID
```

The payment workflow handles:
- Payment success and failure.
- Pending and expired payments.
- Payment retries.
- Webhook-based status updates.
- Duplicate event protection through idempotent handling.
- Backend validation of payment status and amount.

---

## 🔐 Authentication & Security

- JWT-based user authentication.
- bcrypt password hashing.
- Express middleware for protected routes.
- Separate administrative authentication and authorization.
- Backend validation of payment status.
- Payment amount verification against stored orders.
- Environment-based secret management.

---

## 📂 Project Structure

```text id="8f5n2a"
COMMERCE/
│
├── admin/
│   ├── src/
│   │   ├── components/
│   │   └── pages/
│   └── package.json
│
├── back-end/
│   ├── config/
│   │   ├── cloudinary.js
│   │   ├── mongodb.js
│   │   └── personas.js
│   │
│   ├── controllers/
│   │   ├── aiController.js
│   │   ├── cartController.js
│   │   ├── orderController.js
│   │   ├── productController.js
│   │   ├── recommendationController.js
│   │   ├── searchController.js
│   │   └── userController.js
│   │
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scripts/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
└── front-end/
    ├── src/
    │   ├── components/
    │   ├── context/
    │   ├── pages/
    │   └── assets/
    │
    └── package.json
```

---

## 🔌 API Modules

The backend is organized into RESTful API modules.

| API Module | Functionality |
|---|---|
| `/api/user` | Registration, login, profile and authentication |
| `/api/product` | Product catalogue and product details |
| `/api/cart` | Shopping cart operations |
| `/api/order` | Order creation and payment workflows |
| `/api/wishlist` | Wishlist management |
| `/api/recommendations` | Interaction tracking and recommendations |

The semantic search functionality also processes natural-language queries, generates embeddings and returns ranked product results.

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash id="7p9d2k"
git clone https://github.com/SreeshanthM62/COMMERCE.git

cd COMMERCE
```

### 2. Install Frontend Dependencies

```bash id="0j8m2q"
cd front-end

npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash id="2m6w4p"
cd COMMERCE/back-end

npm install
```

### 4. Install Admin Dependencies

Open another terminal:

```bash id="3r7n5v"
cd COMMERCE/admin

npm install
```

### 5. Configure Environment Variables

Create a `.env` file inside the `back-end/` directory.

```env id="4k2b8n"
PORT=4000

MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret

GROQ_API_KEY=your_groq_api_key
JINA_API_KEY=your_jina_api_key

CASHFREE_APP_ID=your_cashfree_app_id
CASHFREE_SECRET_KEY=your_cashfree_secret_key
CASHFREE_WEBHOOK_SECRET=your_cashfree_webhook_secret

ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password

NODE_ENV=development
```

### 6. Start the Backend

```bash id="5n8p3c"
cd back-end

npm run server
```

### 7. Start the Frontend

In a separate terminal:

```bash id="6q4m1d"
cd front-end

npm run dev
```

### 8. Start the Admin Dashboard

In another terminal:

```bash id="7r2p9k"
cd admin

npm run dev
```

Configure the frontend and admin API base URLs to point to the backend running on port 4000.

**Note:** Configure MongoDB, Cloudinary, Groq, Jina and Cashfree credentials before running the application. Set up the Cashfree webhook endpoint in the payment provider dashboard. Never commit `.env` files or API secrets to GitHub.

---

## ☁️ Deployment

The application uses separately deployable services:

| Component | Deployment / Service |
|---|---|
| Frontend | Vercel |
| Backend | Vercel |
| Database | MongoDB Atlas |
| Image Storage | Cloudinary |
| Payment Gateway | Cashfree |
| AI Services | Groq and Jina APIs |

Production environment variables, CORS settings and payment webhook configurations must be maintained separately for each deployment environment.

---

## 🔮 Future Improvements

- Replace the in-memory product interaction matrix with a scalable recommendation pipeline.
- Introduce ANN vector indexing for faster semantic retrieval as the catalogue grows.
- Combine collaborative filtering with content-based recommendations.
- Implement pagination and caching for larger product catalogues.
- Add automated testing for authentication, search, recommendations and payment workflows.
- Introduce advanced inventory and stock management.
- Add analytics dashboards for product discovery and conversion tracking.

---

## 📚 Skills Demonstrated

- Full-Stack Web Development
- REST API Design and Development
- AI/LLM API Integration
- Semantic Search and Embeddings
- Hybrid Information Retrieval
- Cosine Similarity
- Personalized Recommendation Systems
- JWT Authentication and Authorization
- MongoDB and Mongoose
- Payment Gateway Integration
- Webhook Handling and Payment Verification
- Cloud Image Storage
- Backend Development and API Integration

---

## ⭐ Repository Highlights

- End-to-end e-commerce application with separate customer and admin interfaces.
- AI-powered natural-language product discovery.
- Hybrid semantic and keyword-based search.
- Personalized recommendations using user interaction signals.
- Secure authentication and protected administrative workflows.
- Cashfree payment integration with backend verification and webhook handling.
- Cloudinary-based product image management.
