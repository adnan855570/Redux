# Redux Shopping Cart (React + Redux)

A small React app that shows the classic **Redux** architecture on a shopping cart: actions, constants, reducers, a store, and container components connected with `react-redux`.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white) ![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=white)

## How it works

- **Actions** (`src/services/actions/actions.jsx`): `addToCart` and `removeToCart`
- **Constants** (`src/services/constant.jsx`): action types
- **Reducers** (`src/services/reducers/`): the cart reducer adds and removes items
- **Containers** (`src/containers/`): connect `Header` and `Home` to the store with `mapStateToProps` / `mapDispatchToProps`

## Run it

```bash
npm install
npm run dev
```

See also: [Redux Toolkit](https://github.com/adnan855570/Redux_Toolkit).

---

Made by [Adnan Khan](https://github.com/adnan855570) · AI / ML Engineer
