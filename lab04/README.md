# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Nuttawat Chumpee_ |
| **Nickname** | _Ken_ |
| **Student ID** | _692115014_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| _add one row for each of your routes_ | |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_

400 mean bad request ,while 404 mean not found. the order was lost because it was not saved in the file. i learn mostly about express how to use it and without it what happen ,also learn so req.status and the number that shown

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
i use gemini as a helper to help understand what i have to do what im missing and why don't this code work. also asking it why does this code work and my one doesnt work. the difinition of the code and what it do