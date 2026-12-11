# Storea: Product Catalogue and Cart (React Native + Redux Toolkit)

**A React Native shopping app that loads products from a REST API, shows details in a modal, and manages a cart with a live total using Redux Toolkit.**

![React Native](https://img.shields.io/badge/React_Native-0.72-61DAFB?style=flat-square&logo=react&logoColor=black)
![Redux](https://img.shields.io/badge/Redux_Toolkit-2.2-764ABC?style=flat-square&logo=redux&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-REST-5A29E4?style=flat-square&logo=axios&logoColor=white)
![Lottie](https://img.shields.io/badge/Lottie-animations-00DDB3?style=flat-square)

---

## Features

- Product list fetched with Axios from [Fake Store API](https://fakestoreapi.com/products)
- Product detail modal with image, description and price
- Add to cart, increase or decrease quantity, per-item and overall totals (Redux Toolkit slice)
- Animated Lottie splash screen
- Stack navigation (React Navigation)

## Architecture

```
Src/
├── redux/
│   ├── store.js          configureStore
│   └── cartSlice.js      addToCart / incrementQuantity / decrementQuantity
├── screens/
│   ├── HomeScreen.js
│   └── ProductScreen.js
├── components/
│   ├── ProductList.js
│   ├── ProductDetailModal.js
│   ├── Cart.js
│   └── SplashScreen.js
└── Assets/Animation/     Lottie JSON files
```

Data flow: `HomeScreen` → Axios GET → `ProductList` → user taps **Add** → `dispatch(addToCart(product))` → `Cart` reads state with `useSelector` and computes the total.

## Run it locally

```bash
git clone https://github.com/rajul97/Storeashoppingdummy_app.git
cd Storeashoppingdummy_app
npm install
npx react-native start
```

This repository contains the JavaScript source. To run it on a device, create a React Native 0.72 project and copy `App.js`, `index.js` and `Src/` into it, then `npx react-native run-android` or `run-ios`.

## Tech stack

React Native 0.72 · Redux Toolkit · React Redux · Axios · React Navigation · Lottie · React Native Paper · Reanimated

---

**[Rajul Gupta](https://github.com/rajul97)** · React Native developer, 2024
