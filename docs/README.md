# CPU Scheduling Simulator

Interactive OS process state diagram and CPU scheduling simulator built with Vue 3 and Vite.

## Features

- Animated OS process lifecycle diagram (`New → Ready → Running → Waiting → Terminated`)
- Interactive Practice Mode supporting **FCFS**, **SJF**, **SRT** (preemptive), and **Round Robin** scheduling
- Live ready/waiting/terminated queues, process table, event log, and completion statistics (average waiting time, turnaround time, throughput)
- Deployed to GitHub Pages via `.github/workflows/deploy.yml`

## Project Setup

```sh
npm install
```

### Development Server

```sh
npm run dev
```

### Production Build

```sh
npm run build
```

## Documentation

- [SRT Quick Reference](./SRT_QUICK_REFERENCE.md)
- [SRT Demo Script](./SRT_DEMO_SCRIPT.md)
- [SRT Presentation Script](./SRT_PRESENTATION_SCRIPT.md)
- [Speaker Notes](./SPEAKER_NOTES.md)
