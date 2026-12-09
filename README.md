
<img width="800" height="400" alt="ezgif-357e14b80eeb2fec" src="https://github.com/user-attachments/assets/c96a565b-e940-4bbe-b575-92333668c628" />



# T-Shop

A fashion storefront and merchant dashboard built with React. Shoppers browse men’s and women’s clothing, pick a size and color, and check out. Signed-in users can open a dashboard and manage the product catalog.

**T-Shop** was released as a free learning resource for React front-end developers by [Nomso Freedom-john (Amadi Chinonso Freedom)](https://www.linkedin.com/in/amadi-chinomso). The original post is here: [free React learning resource](https://lnkd.in/p/eythEJSG). The public repository is [github.com/fedIce/tshop](https://github.com/fedIce/tshop).

Live demo: [fedice.github.io/tshop](https://fedice.github.io/tshop)

The interface is built for large screens. Below the `md` breakpoint the app shows a notice that smaller devices are not supported yet.

---

## What this project shows

This is a single React app that covers the pieces recruiters usually look for in a junior-to-mid front-end portfolio piece:

- A multi-page store with shared layout, nested routes, and protected routes
- Client state split across **React Context** (cart, gender, auth session) and **Redux** (persisted user and theme)
- A real backend boundary: **Firebase Authentication** and **Cloud Firestore** for users and products
- A checkout hand-off to a local payments service that returns a Paystack-style authorization URL
- A dashboard for listing, adding, editing, and deleting products

Prices are shown in Nigerian naira (₦).

---

## Storefront

| Area | What it does |
| --- | --- |
| Home | Category tiles plus a “New In” sports section |
| Categories | New In, clothes, shoes, accessories, sports, activewear, outlet |
| Men / Women | A gender switch filters the catalog |
| Product page | Image, price, discount, size, and color. Add to cart from here |
| Cart | Line items, quantity, discount, and order total |
| Checkout | Contact and address, then a payment request |
| Account | Email and password sign up and sign in |

Category labels, sizes, and a starter product list live in `src/data.json`. The live catalog is loaded from the Firestore `Products` collection and filtered by gender and category.

---

## Dashboard

`/dashboard` is wrapped in a route guard. Visitors who are not signed in are sent to sign in.

| Route | Status |
| --- | --- |
| `/dashboard/main` | Product list and add / edit form. Create, update, and delete against Firestore |
| `/dashboard/product` | Overview cards (orders and sales) and a top-sellers panel. Figures on this screen are static |
| `/dashboard/order` | Placeholder |
| `/dashboard/chats` | Placeholder |

The sidebar currently links the catalog view and logout. Orders and messages are routed but not built out.

---

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 18, Create React App |
| Styling | Tailwind CSS, Headless UI, Heroicons |
| Routing | React Router 6, including nested routes and auth guards |
| Client state | React Context, Redux, Redux Thunk, redux-persist |
| Backend | Firebase Auth and Cloud Firestore (modular v9 SDK) |
| Hosting | GitHub Pages (`gh-pages`) |

---

## How the app is put together

```
Browser
  └── React Router
        ├── Store layout (header, side nav, outlet)
        │     cart context · gender context
        └── Dashboard layout (auth required)
              product admin

AuthProvider  ──►  Firebase Auth + Users collection
Database      ──►  Firestore Products collection
Redux persist ──►  localStorage (user, theme)
Checkout      ──►  POST http://127.0.0.1:5000/send
```

**Routing.** `src/App.js` nests store pages under one layout and dashboard pages under another. `/` redirects to `/home`. `/tshop` redirects to `/home` so the GitHub Pages path still lands on the shop.

**Auth.** `RequireAuth` blocks the dashboard. `RequireNoAuth` keeps signed-in users off the sign-in and sign-up screens. The signed-in profile is written to Firestore under `Users/{uid}` and mirrored into Redux so it survives a refresh.

**Catalog.** `src/databse.js` is the data layer. `Database` reads and writes products. `User` handles sign-in, sign-up, profile updates, and the payment calls. Sizes and category names still come from the local JSON file.

**Cart.** `ChartContext` keeps the cart in memory: add, remove, update size or color, subtotal, and discount. The cart is not persisted and is not written to Firestore.

**Checkout.** The form collects card fields for the UI, then sends `{ email, amount }` to a local server at `http://127.0.0.1:5000/send`. The response is expected to include `authorization_url`, and the browser navigates there. A verify call exists at `/transaction/verify`. That server is not part of this repository, so checkout needs it running separately.

---

## Routes

| Path | Screen |
| --- | --- |
| `/home` | Store home |
| `/shop/:category` | Category listing |
| `/product/:id` | Product detail |
| `/cart` | Cart and checkout |
| `/signin` | Sign in (guests only) |
| `/signup` | Sign up (guests only) |
| `/dashboard/main` | Product admin |
| `/dashboard/product` | Sales overview |

---

## Project structure

```
src/
  App.js                     routes and providers
  index.js                   Redux store, persist, router
  databse.js                 Firestore and auth data layer
  data.json                  categories, sizes, sample products
  config/firebase/           Firebase app init (env-based)
  GlobalContexts/            Auth, cart, gender, route guards
  store/                     Redux actions, reducers, action types
  Screens/
    Auth/                    Sign in, sign up
    Store/                   Home, category, product, cart
    Dashboard/               Layout, product admin, overview
  Components/                Header, side nav, cards, alerts, cart icon
```

---

## Run it locally

You need Node.js and npm.

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000). The dev server reloads when you save a file.

### Firebase

Create a Firebase project with **Email/Password** authentication and a **Cloud Firestore** database. Add a `.env` file in the project root and fill in the web app config:

```bash
REACT_APP_API_KEY=
REACT_APP_AUTHDOMAIN=
REACT_APP_DATABASE_URL=
REACT_APP_PROJECT_ID=
REACT_APP_STORAGE_BUCKET=
REACT_APP_MESSAGING_SENDER_ID=
REACT_APP_APP_ID=
```

Restart `npm start` after changing these values. Create React App only exposes variables that start with `REACT_APP_`.

Suggested Firestore shape:

**Products**

```json
{
  "title": "Indi Sports Bra",
  "image": "https://...",
  "price": 13000.34,
  "discount_price": 2000,
  "gender": "female",
  "categories": ["activewear", "sports", "newin"],
  "sizes": [
    { "size": "sm", "colors": ["red", "yellow"] }
  ]
}
```

**Users** (document id = Firebase Auth uid)

```json
{
  "uid": "...",
  "email": "shopper@example.com",
  "firstname": "Ada",
  "lastname": "Okeke",
  "address": "Lagos",
  "phoneNumber": "08000000000"
}
```

Without these keys the shop UI still loads, and sign-in, the catalog, and the dashboard will fail when they call Firebase.

### Payments

Checkout expects a local API:

- `POST http://127.0.0.1:5000/send` with `{ "email", "amount" }`, returning an object whose `authorization_url` is used as the redirect
- `GET http://127.0.0.1:5000/transaction/verify?ref=...`

That service is outside this repo. You can click through the store, cart, and dashboard without it. The pay button will fail until the server is running.

### Scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Development server |
| `npm test` | Jest via Create React App |
| `npm run build` | Production build in `build/` |
| `npm run deploy` | Build, then publish `build/` with `gh-pages` |

The `homepage` field in `package.json` is `https://fedIce.github.io/tshop`, which is what `gh-pages` publishes to.

---

## Good places to read first

If you are reviewing the code or learning from it, start here:

1. `src/App.js` — route map and which providers wrap the tree
2. `src/index.js` — store, thunk, and redux-persist
3. `src/GlobalContexts/AuthProvider` — Firebase auth state and the context API
4. `src/GlobalContexts/RequireAuth` and `RequireNoAuth` — route guards
5. `src/databse.js` — every Firestore read and write
6. `src/Screens/Store/ProductPage` — size, color, and add to cart
7. `src/Screens/Store/CartPage` — totals and the checkout panel
8. `src/Screens/Dashboard/Product` — admin list and form

---

## Scope notes

A few paths are intentionally thin, which is useful to know when reading the repo as a learning project:

- Orders and messages in the dashboard are placeholder routes
- The sales numbers on the overview screen are hard-coded
- The cart lives in React state only and clears on refresh
- Checkout depends on a separate local payments server
- Layout targets wide screens; phones see a full-page notice

---

## Author

**Amadi Chinonso Freedom** (Nomso Freedom-john)

- LinkedIn: [linkedin.com/in/amadi-chinomso](https://www.linkedin.com/in/amadi-chinomso)
- Original giveaway: [lnkd.in/p/eythEJSG](https://lnkd.in/p/eythEJSG)
- Repository: [github.com/fedIce/tshop](https://github.com/fedIce/tshop)
