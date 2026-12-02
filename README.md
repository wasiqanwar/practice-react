# FoodKhao (React practice)

Learning stage: Built in 2024 while practicing React components, hooks, and routing.

A practice React app from 2024 (work took place in September and October). It is a restaurant listing UI I used to practice React, not a production product. The footer listed in the old README was never built (the Footer file is empty).

## What it does

- Header with logo, Home / About Us / Contact Us links, a Cart label, and a Login button that only switches between "Login" and "Log Out"
- Home page that loads a restaurant list, with a search box and a Top Rated Restaurants button
- Restaurant cards (image, name, rating, cuisine, delivery time) that link to a menu page
- Menu page that loads items for the selected restaurant
- About and Contact routes, a shimmer placeholder while data is loading, and a basic error route

The list and menu data come from public Swiggy API URLs in the code. Those requests may fail depending on the network.

## Tech

React, React Router, and Parcel (JavaScript)

## How to run it locally

```bash
npm install
npm start
```

`npm start` runs Parcel on `index.html`. Open the local URL Parcel prints.

## What I practiced

- Splitting a UI into components
- `useState` and `useEffect`, including fetching data
- Client-side routing with React Router
- A search box and a simple filter button
