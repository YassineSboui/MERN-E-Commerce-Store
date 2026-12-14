# MERN E-Commerce Store

An online store built with MongoDB, Express, React and Node. Shoppers browse, search and review products, check out in four steps and pay with PayPal. Admins manage products, users and orders.

## What it does

- Product catalogue with search on product names and pagination (10 products per page).
- Carousel of the three top-rated products on the home page.
- Reviews: a signed-in user can post one rating (1 to 5) and comment per product. The product's average rating and review count are recalculated on each review.
- Cart, shipping address and session are kept in `localStorage`.
- Four-step checkout: sign in, shipping, payment method, place order. Shipping is free above 100, otherwise 100. Tax is 15% of the items price.
- Payment on the order page with the PayPal button. The client fetches the PayPal client id from `GET /api/config/paypal`, so it is not built into the front-end bundle.
- JWT auth: tokens signed with `JWT_SECRET`, valid for 30 days, sent as `Authorization: Bearer <token>`. Passwords are hashed with bcrypt.
- Admin screens: list, edit and delete users (including the admin flag); create, edit and delete products with JPG/PNG image upload; list all orders and mark them as delivered.
- Seeder script that loads 3 sample users (one admin) and 6 sample products, or clears the collections.

## Stack

- Front end: React 18, React Router 6, Redux (store built with Redux Toolkit's `configureStore`, thunk actions, 21 reducers), React Bootstrap, axios, react-helmet, react-paypal-button-v2. Created with Create React App.
- Back end: Node, Express 4, Mongoose 6 (MongoDB), jsonwebtoken, bcryptjs, multer, morgan, express-async-handler.
- Tooling: nodemon, concurrently.

## Project structure

```
backend/
  config/db.js        MongoDB connection
  controllers/        product, user and order handlers
  data/               seed users and products
  middleware/         protect, admin, not-found and error handlers
  models/             User, Product, Order (Mongoose)
  routes/             product, user, order and upload routes
  seeder.js           import or destroy sample data
  server.js           Express app
frontend/src/
  actions/            thunk action creators
  reducers/           21 reducers
  screens/            15 screens
  components/         header, footer, carousel, pagination, rating, search box, checkout steps
  store.js
uploads/              product images uploaded from the admin screen
```

## Run locally

You need Node and npm, a MongoDB database and a PayPal sandbox client id.

1. Install dependencies. Install the root first: the front end imports `@reduxjs/toolkit`, which is only listed in the root `package.json`.

   ```
   npm install
   npm install --prefix frontend
   ```

2. Create a `.env` file in the repository root:

   ```
   NODE_ENV=development
   PORT=5000
   MONGO_URI=YOUR_MONGODB_URI
   JWT_SECRET=YOUR_JWT_SECRET
   PAYPAL_CLIENT_ID=YOUR_PAYPAL_SANDBOX_CLIENT_ID
   ```

   The React dev server proxies API calls to `http://127.0.0.1:5000`, so keep `PORT=5000` or change the `proxy` in `frontend/package.json`.

3. Optional: load the sample data with `npm run data:import`. `npm run data:destroy` clears orders, products and users. The admin account is defined in `backend/data/users.js`.

4. Start the API and the React app together:

   ```
   npm run dev
   ```

   The API runs on http://localhost:5000 and the React app on http://localhost:3000.

Other scripts: `npm run server` (API only, with nodemon), `npm run client` (React app only), `npm start` (API with node). With `NODE_ENV=production`, Express serves `frontend/build`, which you build with `npm run build --prefix frontend`.

## API endpoints

23 endpoints: 22 in `backend/routes` and `GET /api/config/paypal` in `server.js`. "Signed in" means a valid bearer token. "Admin" means signed in with `isAdmin` set.

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| GET | `/api/products` | No | List products (`keyword`, `pageNumber` query) |
| GET | `/api/products/top` | No | Three top-rated products |
| GET | `/api/products/:id` | No | One product |
| POST | `/api/products` | Admin | Create a sample product to edit |
| PUT | `/api/products/:id` | Admin | Update a product |
| DELETE | `/api/products/:id` | Admin | Delete a product |
| POST | `/api/products/:id/reviews` | Signed in | Add a review |
| POST | `/api/users` | No | Register |
| POST | `/api/users/login` | No | Log in and get a token |
| GET | `/api/users/profile` | Signed in | Own profile |
| PUT | `/api/users/profile` | Signed in | Update own profile |
| GET | `/api/users` | Admin | List users |
| GET | `/api/users/:id` | Admin | One user |
| PUT | `/api/users/:id` | Admin | Update a user |
| DELETE | `/api/users/:id` | Admin | Delete a user |
| POST | `/api/orders` | Signed in | Create an order |
| GET | `/api/orders/myorders` | Signed in | Own orders |
| GET | `/api/orders/:id` | Signed in | One order |
| PUT | `/api/orders/:id/pay` | No | Mark an order as paid |
| PUT | `/api/orders/:id/deliver` | Admin | Mark an order as delivered |
| GET | `/api/orders` | Admin | List all orders |
| POST | `/api/upload` | No | Upload a product image (form field `image`, JPG or PNG) |
| GET | `/api/config/paypal` | No | PayPal client id |

## Notes

- `PUT /api/orders/:id/pay` and `POST /api/upload` have no auth middleware in this code.
- The pay handler sets `isPaid` and `paidAt` only. Storing the PayPal payment result is commented out.
