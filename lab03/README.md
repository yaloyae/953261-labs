# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | _Nuttawat Chumpee_ |
| **Nickname** | _ken_ |
| **Student ID** | _692115014_ |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

The first await waits for the server to reply with a package, and the second await waits to open that package and read what is inside. 
While waiting, the page shows a loading message or spinner. If something goes wrong, the page shows an error message instead.
## AI-use statement

I use gemini to guide me pass dificult question. i mainly use AI to give me example and outline of what the answer going to look like
