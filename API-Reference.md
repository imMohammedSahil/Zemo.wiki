# API Reference & Data Models

This page documents the REST API surface and primary MongoDB schemas implemented in Zemo.

---

## REST Endpoints

### Product Routes (`/product`)

- **`POST /product/track`**
  - **Description**: Submits a product URL for surveillance and metadata extraction.
  - **Rate Limit**: 100 requests per 15 minutes.
  - **Request Body**:
    ```json
    {
      "url": "https://www.amazon.in/dp/B0DJMQ3N5F",
      "email": "user@example.com"
    }
    ```
  - **Response (200 OK)**:
    ```json
    {
      "_id": "6ad71e366b2c6422ae682ab4",
      "asin": "B0DJMQ3N5F",
      "title": "Samsung Galaxy Tab S10 FE",
      "currentPrice": 42999,
      "mrp": 54999,
      "source": "amazon",
      "alreadyTracked": false
    }
    ```

- **`GET /product/:id`**
  - **Description**: Returns detailed product specifications, current price, and computed deal scores.

- **`POST /product/reset-product-cache/:id`**
  - **Description**: Purges cached review summaries and bank offers for a given product identifier.

---

### Price History Routes (`/price-history`)

- **`GET /price-history/:productId`**
  - **Description**: Returns the longitudinal price series for chart visualization.
  - **Query Parameters**:
    - `refresh` (boolean): When true, forces a fresh re-scrape and historical synchronization.
  - **Response (200 OK)**:
    ```json
    [
      { "price": 46999, "recordedAt": "2026-10-01T04:00:00.000Z" },
      { "price": 44999, "recordedAt": "2026-10-15T04:00:00.000Z" },
      { "price": 42999, "recordedAt": "2026-11-20T04:00:00.000Z" }
    ]
    ```

---

### Alert & Notification Routes (`/alert`, `/notifications`)

- **`POST /alert/create`**
  - **Description**: Creates or updates a price target alert.
  - **Request Body**:
    ```json
    {
      "productId": "6ad71e366b2c6422ae682ab4",
      "targetPrice": 40000,
      "tolerance": 500,
      "email": "user@example.com"
    }
    ```

- **`GET /notifications`**
  - **Description**: Fetches recent price-drop alerts and transactional notifications.
  - **Query Parameters**:
    - `email` (string): Filters notifications for a specific user.

---

### User & Authentication Routes (`/user`)

- **`POST /user/google-login`**
  - **Description**: Authenticates a user via Google OAuth2 token verification.
- **`PUT /user/update-profile`**
  - **Description**: Updates profile details (name, location) with validated parameters.
- **`POST /user/upload-pfp`**
  - **Description**: Handles avatar uploads with file type restrictions and sanitization.

---

### Health & Diagnostics (`/health`)

- **`GET /health`**
  - **Description**: Returns real-time subsystem operational health.
  - **Response (200 OK)**:
    ```json
    {
      "status": "operational",
      "service": "Zemo Backend API",
      "version": "1.0.0",
      "environment": "production",
      "database": {
        "status": "connected",
        "name": "zemo"
      },
      "services": {
        "browserAutomation": "Playwright Chromium (v1.58.2)",
        "cognitivePipeline": "Google Gemini 2.5 Flash + Meta-Llama-3-8B",
        "scheduler": "Node-Cron 15-Minute Surveillance Mutex Daemon",
        "emailEngine": "Nodemailer SMTP Transactional Engine"
      }
    }
    ```

---

## Data Models

```mermaid
erDiagram
    PRODUCT ||--o{ PRICE_HISTORY : tracks
    PRODUCT ||--o{ ALERT : triggers
    PRODUCT ||--o| REVIEW : analyzes
    USER ||--o{ ALERT : owns
    USER ||--o{ NOTIFICATION : receives

    PRODUCT {
        ObjectId _id PK
        string asin
        string title
        number currentPrice
        number mrp
        string source
        string[] trackedBy
        date createdAt
    }

    PRICE_HISTORY {
        ObjectId _id PK
        ObjectId productId FK
        number price
        date recordedAt
    }

    ALERT {
        ObjectId _id PK
        ObjectId productId FK
        string email
        number targetPrice
        number tolerance
        boolean triggered
    }

    REVIEW {
        ObjectId _id PK
        ObjectId productId FK
        number sentimentScore
        json aspectRatings
        string summary
    }

    USER {
        ObjectId _id PK
        string googleId
        string email
        string name
        string profilePicture
    }
```
