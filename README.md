# IUBPC — Events & Wings 3D Folio Archive

An interactive **3D archival folio** of every event and specialized wing of the IUB Programming Club (IUBPC), featuring physical 3D shelf geometry and ink-bleed detail posters.

## Features

- 3D shelf / folio browser for events & wings
- Detail posters with ink-bleed styling
- Firebase-backed data
- Next.js app router with polished Tailwind UI

## Tech Stack

Next.js 15, React 19, TypeScript, Tailwind CSS 4, Firebase, Motion

## Getting Started

```bash
git clone https://github.com/SefatRafeen/iubpc-events.git
cd iubpc-events
npm install
cp .env.example .env   # fill in Firebase config
npm run dev   # http://localhost:3000
```

## Build

```bash
npm run build
npm start
```

## Project Structure

```
iubpc-events/
├── app/                  # Next.js routes
├── components/
├── hooks/
├── lib/
├── public/
└── package.json
```

## License

IUB Programming Club project. For club/educational use.
