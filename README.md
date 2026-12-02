# mohamer-restaurant-app

**Live demo:** https://ziadtaham.github.io/mohamer-restaurant-app/

﻿# Restaurant Mohamer App

A mobile-first restaurant ordering companion application.

## What it does
This application provides a simple and fast interface for viewing restaurant menus and ordering food. It uses standard React Native components. The layout is responsive and strictly typed.

## Tech
- React Native
- Expo
- TypeScript

## Architecture
```mermaid
flowchart TD
    A[App Component] --> B[FlatList Menu]
    B --> C[Menu Items]
    A --> D[State Management]
```

## Getting started
```bash
npm install
npx expo start
```

