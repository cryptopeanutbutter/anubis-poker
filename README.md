# Anubis Poker

An Egyptian-themed, real-time **Texas Hold'em** web client. Players deposit testnet ETH for chips, join tables, and play multiplayer hands over websockets.

> ⚠️ Runs on the **Sepolia testnet** only — chips have no real monetary value. For learning/experimentation.

## Stack
- **React** (Create React App) + **Tailwind CSS**
- **Socket.IO** client for live game state
- Testnet ETH deposit / cash-out flow (3% house fee on withdrawals)

## Features
- Lobby with live table list, blinds and seat counts
- Buy-in and real-time Hold'em play (fold / check / call / bet / raise / all-in)
- Cashier: deposit via tx hash verification, withdraw to an ETH address

## Run it
```bash
cp .env.example .env     # set REACT_APP_SOCKET_URL / REACT_APP_API_URL to your backend
npm install
npm start
```

The frontend expects a Socket.IO + REST backend (not included in this repo) that handles sessions, tables, the escrow wallet and payouts.

## Layout
```
src/components/   # Lobby, PokerTable, Cashier, Header
src/hooks/        # useSocket (game events), useSession
src/utils/        # chip/ETH formatting, helpers
```
