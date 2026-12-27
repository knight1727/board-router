# Board router

Finds the copper tracks of a two-layer circuit board.

![Tool](report/figures/tool.png)

## Features

- Guided shortest-path search (A*) with a binary heap
- Tracks negotiate for space instead of blocking each other
- Separate check of every finished board

## Results

| Connections | One by one | Negotiation |
|---|---|---|
| 60 | 20 of 30 boards | 30 of 30 |
| 80 | 0 of 30 | 30 of 30 |
| 100 | 0 of 30 | 20 of 30 |

Method and limits: [report](report/report.pdf).

## Run it

Needs Node.js 22 or newer. There are no packages to install.

```
npm start              # http://127.0.0.1:4401
npm test
npm run experiments
```

Above 120 connections the test board is too full for both methods. The boards are random, not real products.

Developed with AI assistance (Claude).
