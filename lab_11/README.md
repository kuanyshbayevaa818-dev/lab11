# Lab 11: React Native Fundamentals
**Date:** 27.03.2026  
**Course:** Frontend Development  

---

## Project Structure
```
Lab_11/
├── task1/                          # Lab 11.1 - Expo Setup and Core Components
│   ├── App.tsx
│   ├── src/
│   │   └── components/
│   │       ├── ProfileCard.tsx
│   │       └── ContactSection.tsx
│   ├── package.json
│   └── README.md
│
├── task2/                          # Lab 11.2 - Lists, Navigation, Platform Code
│   ├── App.tsx
│   ├── src/
│   │   ├── components/
│   │   │   └── ProductItem.tsx
│   │   ├── screens/
│   │   │   ├── ProductListScreen.tsx
│   │   │   └── ProductDetailScreen.tsx
│   │   └── data/
│   │       └── products.ts
│   ├── package.json
│   └── README.md
│
└── README.md                       # This file
```

---

## React Native vs React (Web)

| Aspect | React (Web) | React Native |
|--------|-------------|--------------|
| Renderer | DOM (browser) | Native iOS / Android components |
| Container | `div` | `View` |
| Text | `p`, `span` | `Text` |
| Input | `input` | `TextInput` |
| Button | `button` | `TouchableOpacity`, `Pressable` |
| Scroll | CSS overflow | `ScrollView` |
| Lists | `map()` | `FlatList`, `SectionList` |
| Styling | CSS classes | `StyleSheet` API |
| Layout | CSS Flexbox | StyleSheet Flexbox |
| Events | `onClick` | `onPress` |
| Images | `<img>` | `<Image>` (requires width/height) |
| Navigation | React Router | React Navigation |

### Key Differences Explained

**No CSS** — React Native uses `StyleSheet.create()` instead of CSS files.
All styles are JavaScript objects with camelCase properties (e.g. `backgroundColor` not `background-color`).

**No HTML tags** — You cannot use `div`, `span`, `p` etc. Every layout element is `View`, every text is inside `Text`.

**Flexbox default** — In React Native, `flexDirection` defaults to `'column'` (not `'row'` like in CSS).

**Images need explicit size** — Unlike web, `<Image>` in React Native requires explicit `width` and `height` in styles, otherwise it won't render.

---

## Lab 11.1 — Core Components

### What was built
- Expo project with TypeScript (blank template)
- `ProfileCard` component — displays avatar, name, role, and bio
- `ContactSection` component — form with email, phone, message inputs and submit button

### Core Components used
- `View` — container (replaces `div`)
- `Text` — displays text (replaces `p`, `span`)
- `Image` — displays avatar image
- `TextInput` — handles user input for email, phone, message
- `TouchableOpacity` — submit button with opacity feedback
- `ScrollView` — makes screen scrollable
- `StyleSheet` — styling API

### How to run
```bash
cd task1
npm install
npx expo start
```
Scan QR code with Expo Go app on your phone.

---

## Lab 11.2 — Lists, Navigation, Platform Code

### What was built
- Product list screen using `FlatList`
- Product detail screen with full product info
- Stack navigation between two screens using React Navigation
- Platform-specific styling for iOS and Android
- Pull-to-refresh on the product list

### Navigation Setup
React Navigation with `createNativeStackNavigator` is used.
```
ProductList Screen  →  (tap product)  →  ProductDetail Screen
      ↑                                         |
      └──────────── (header back button) ────────┘
```

`NavigationContainer` wraps the entire app. `Stack.Navigator` manages the screen stack. Screen params are typed with `RootStackParamList` for TypeScript safety.

### Platform-Specific Code
`Platform.select()` is used in `ProductDetailScreen` to apply different shadow styles:
- **iOS** — uses `shadowColor`, `shadowOffset`, `shadowOpacity`, `shadowRadius`
- **Android** — uses `elevation`

This is necessary because iOS and Android handle shadows differently.

### FlatList vs ScrollView
`FlatList` is used instead of `ScrollView` for the product list because:
- `FlatList` only renders items that are visible on screen (lazy rendering)
- `ScrollView` renders all items at once — bad for long lists
- `FlatList` has built-in support for `refreshControl`, `keyExtractor`, `ListHeaderComponent`

### How to run
```bash
cd task2
npm install
npx expo start
```
Scan QR code with Expo Go app on your phone.

---

## Setup Requirements

- Node.js 18+
- npm
- Expo Go app on mobile device (iOS or Android)
- Both device and computer on the same WiFi network

---

## Git Commit History

### task1
```
feat: initialize Expo project with blank TypeScript template
feat: add ProfileCard component with View, Text, Image, StyleSheet
feat: add ContactSection component with TextInput and TouchableOpacity
```

### task2
```
feat: initialize Expo project for Lab 11.2
feat: add products data and ProductItem component with FlatList
feat: add ProductListScreen and ProductDetailScreen
feat: setup React Navigation with Stack.Navigator and platform-specific styles
```

---

## AI Usage Report

**Tool used:** Claude (Anthropic)

**Prompts used:**
- "Give me step by step guide for Lab 11 React Native"
- "Give me App.tsx for lab 11.1 and lab 11.2"
- "Give me full README for the project"

**How I modified / verified the code:**
- Ran each file in Expo Go on physical device to verify it renders correctly
- Checked TypeScript errors in VS Code
- Modified `name`, `role`, `bio` props in ProfileCard to use my own information
- Verified navigation works by tapping products and using back button

**What I learned:**
- React Native uses `View` and `Text` instead of HTML tags
- `StyleSheet.create()` replaces CSS, all properties are camelCase
- `FlatList` is more performant than `ScrollView` for lists
- React Navigation requires wrapping the app in `NavigationContainer`
- Platform-specific code with `Platform.select()` handles iOS/Android differences
- Expo simplifies the React Native setup with managed workflow and QR code preview