# Mayowa Makinde Portfolio (2022)

My first portfolio site. It is a personal site with a home page, an about section, a list of my frameworks and languages, and a projects page with live links to each project and its GitHub repo.

## Status

This is an old portfolio and it is no longer my current one. My current portfolio is [mayowamakinde.dev](https://www.mayowamakinde.dev), built from the [mayowacv](https://github.com/mayormankind/mayowacv) repo. This site still runs at [mankind-portfolio.vercel.app](https://mankind-portfolio.vercel.app/).

## What the site has

- Home: a short intro as a software engineer with a Mail Me button that opens an email to mayowamakinde23@gmail.com
- About: a photo and a short bio
- Frameworks and Languages: React, React Native, TypeScript, JavaScript, HTML, CSS and Tailwind CSS
- Projects: a project list that can be filtered by Front-end, Full Stack and Games, with a live link and a GitHub link on each card
- Contact footer: links to GitHub, email, Instagram, LinkedIn and YouTube
- Dashboard: an admin page at `/dashboard` to add, edit and delete projects

## Projects listed

The repo holds a list of nine projects in `src/Components/Constants.jsx`:

- EIT's Website: the official site of Essential Interlink Technologies, an engineering and electronics company
- FaithStream: the Lightgram app, a central web app for a readers community
- HoistMe: a CMS to create a free business portfolio
- ResCALC: a resistor value calculator that uses the color band code
- Pick n' Toe: a multiplayer Tic-Tac-Toe game
- HillTop Snake: a Snake game for PC
- Mongfrens: an anonymous messaging app with a timer for self-destructing messages
- WordList: a character randomizer that gives all possible combinations of a set of characters
- Todo App: a simple to-do app

Note that the Projects page does not read this list. It loads projects live from the `mankind-projects` collection in Firestore, so what visitors see depends on that database.

## Tech stack

- React 18 with Vite 4
- Chakra UI 2 for components and dark mode
- Firebase 10 with Firestore for the project list
- React Router 6
- Framer Motion for reveal animations
- react-icons

## Run it locally

```bash
npm install
npm start
```

Open [http://localhost:5173](http://localhost:5173) in your browser. The Firebase config lives in `src/firebase.js`.

Build it with:

```bash
npm run build
```
