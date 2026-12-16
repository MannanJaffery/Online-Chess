# Online Chess

A chess game in the browser with two modes: **pass and play** on one screen, and **online multiplayer** where two players share a room code and moves sync in real time through Firebase.

[![Live demo](https://img.shields.io/badge/Live_demo-chessonline--ten.vercel.app-0E374E?style=flat-square&logo=vercel&logoColor=white)](https://chessonline-ten.vercel.app)
![React](https://img.shields.io/badge/React-0E374E?style=flat-square&logo=react&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-0E374E?style=flat-square&logo=firebase&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-0E374E?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0E374E?style=flat-square&logo=tailwindcss&logoColor=white)

## Features

- **Pass and play**: two players on one device.
- **Online rooms**: create a room, share its ID, and a second player joins with it. The room goes from `waiting` to `active` when the opponent arrives, and each side moves on its own turn.
- **Real-time sync**: the board is stored in Firestore as one document per game, and every move is pushed to both players with a snapshot listener.
- **Rules engine written from scratch**: legal move generation for every piece, check and checkmate detection, castling for both sides, en passant and pawn promotion with a piece-picker dialog.
- **Guest sign-in**: players pick a username and sign in anonymously with Firebase Authentication, so there are no passwords to manage.
- **Responsive UI** with Tailwind CSS, and a winner overlay when the game ends.

## How online play works

```text
Player 1 creates a room  ->  games/{roomId}  { player1, player2: null, status: "waiting", turn: "w" }
Player 2 joins by ID     ->  player2 set, status: "active"
Each move                ->  board (flat array) and turn updated  ->  onSnapshot refreshes both clients
Checkmate                ->  winner recorded on the game document
```

## Tech stack

| Layer | Technology |
| --- | --- |
| UI | React, React Router, Tailwind CSS, Vite |
| Realtime and auth | Firebase Authentication (anonymous) and Cloud Firestore |
| Hosting | Vercel (`vercel.json` rewrites for the single-page app) |

## Run it locally

```bash
git clone https://github.com/MannanJaffery/Online-Chess.git
cd Online-Chess
npm install
cp .env.example .env    # add your Firebase API key
npm run dev             # http://localhost:5173
```

You need a Firebase project with **Anonymous** sign-in enabled and a Firestore database. The project ID and other public config values are set in `src/firebase.js`; only the API key comes from the environment (`VITE_FIREBASE_APIKEY`).

## Project structure

```text
src/pages/        username, modes, local game, online game
src/components/   chessboard (rules and rendering), room creation
src/context/      user context and protected routes
src/firebase.js   Firebase setup
```

## Known limitations and next steps

- Stalemate, draw by repetition and the fifty-move rule are not implemented yet.
- No move history, undo or clocks.
- Firestore security rules should restrict each game document to its two players before this is used beyond a demo.

## Author

Built by **Mannan Jaffery**: [Portfolio](https://mannan.is-a.dev) · [LinkedIn](https://www.linkedin.com/in/mannan-jaffery) · [GitHub](https://github.com/MannanJaffery)
