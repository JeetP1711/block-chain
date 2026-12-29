# Blockchain Learning App (first version)

An early prototype of an exam-prep app for blockchain. Its highlight is a small chain simulation: add blocks, tamper with one, and watch the links break.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=white)

> A fuller version with a larger syllabus and question bank is in [blockchain](https://github.com/JeetP1711/blockchain).

## Features

- **Chain simulation**: add transactions as blocks, then tamper with a block to see the effect
- **Architecture comparison**: centralized, distributed and decentralized networks side by side
- **Topic pages** for the evolution of transactions, blockchain architecture, Merkle trees and cryptographic hash functions
- **Flashcards, quiz and revision** screens

## Status

Prototype. The simulation uses a simplified hash for illustration, not SHA-256. The exam screen, exam countdown and starting progress values are design placeholders.

## Getting started

```bash
git clone https://github.com/JeetP1711/block-chain.git
cd block-chain
npm install
npm run dev
```

Build with `npm run build`, and lint with `npm run lint`.

## Tech stack

React 19, TypeScript, Vite, Tailwind CSS, Framer Motion, Recharts, React Router.

---

Built by [Jeet Patel](https://github.com/JeetP1711)
