<p align="left">
  <img
    width="420"
    alt="Silver Geometric R reList Logo"
    src="https://github.com/user-attachments/assets/ab9b0f45-dd3b-46f2-aad8-a22f6a0e40ba"
  />
</p>

<p align="left">
  <strong>A student marketplace to buy and sell pre-loved items.</strong>
</p>

---

reList is a mini-project built to make it easier for students to find affordable second-hand items and sell things they no longer use.

From books and electronics to clothing and everyday essentials, the idea is to give useful items a second life instead of letting them go to waste.

## Features

- Browse available products.
- Search products by name or keywords.
- Filter products by category and price.
- Sort listings by price, name and date.
- View product details, condition and seller information.
- Add new products through a listing form.
- Form validation when creating listings.
- Save products to a wishlist.
- Add products to a shopping bag.
- Light and dark mode.
- Responsive layout for mobile and desktop.
- LocalStorage to save listings and preferences in the browser.

## Built With

| Technology | Usage |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling |
| JavaScript (ES6+) | Functionality |

## Current Features

### Authentication

- Create an account using your name, email address and password.
- Sign in using registered credentials.
- Firebase email verification to validate user accounts.
- Restricted marketplace access for users who have not verified their email.
- Secure sign-out functionality.

### Marketplace

- Browse products listed by other users.
- Search for products.
- Filter products by category.
- View product descriptions, prices, condition and seller information.
- List new products with a name, description, price, category and condition.
- Upload product images with automatic image compression.
- Track product availability and listing status.

### Buying and Exchanges

- Buy available products listed by other users.
- Make bargain offers on listed products.
- Accept or reject incoming offers.
- Request exchanges by offering one of your own listed products.
- Accept or reject incoming exchange requests.
- Track the status of purchases, offers and exchanges.

### My Space

A personal dashboard that allows users to manage their marketplace activity.

- **My Listings:** View products listed by you.
- **My Purchases:** View products you have purchased.
- **Incoming Requests:** Manage bargain offers and exchange requests received from other users.
- **Sent Requests:** Track offers and exchange requests submitted by you.

## Getting Started

ReList uses Firebase for authentication and database operations. Since the application uses JavaScript ES modules, it needs to be run through a local development server rather than opening the HTML files directly.

### Prerequisites

- A modern web browser.
- A code editor such as Visual Studio Code.
- A local development server (such as the VS Code Live Server extension).
- A Firebase project.

### Running Locally

**1. Clone the repository**

```bash
git clone https://github.com/imamulya/reList-mini-project.git
```

**2. Open the project folder**

Open the downloaded folder in Visual Studio Code or your preferred code editor.

**3. Start a local development server**

Using the VS Code Live Server extension:

- Install Live Server.
- Right-click `index.html`.
- Select **Open with Live Server**.

Alternatively, run the following command from the project directory if Python is installed:

```bash
python -m http.server 8000
```

**4. Open the application**

Visit the local address provided by your development server, such as:

```text
http://localhost:8000
```

**5. Create an account**

Navigate to the sign-up page, register an account and verify your email address using the verification link sent to your inbox.

Once verified, sign in to access the marketplace.
