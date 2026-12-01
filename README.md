# Steam Game Discovery

A MIST 4600: Computer Programming in Business project at the University of Georgia (Fall 2026).

## Problem

My app helps Steam players decide which games are worth trying by comparing genres, game modes, prices, and positive player reviews.

## What it does

1. Genres: ranks genres by average positive review percentage.
2. Game modes: uses Gemini to classify a reproducible random sample of 100 games into single-player only, multiplayer only, both, or unknown, then compares average ratings using pandas.
3. Pricing: compares average ratings for free and paid games using all 1,000 games.

The app combines these findings into a recommendation. AI mode labels may be inaccurate, categories overlap, and prices are historical dataset values.

## Data

[Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset), attributed to artermiloff. This project uses the course's `steam_games.csv` subset of 1,000 heavily reviewed games.

## How to run it

1. Download the notebook and `steam_games.csv` from this repository.
2. Open the notebook in Google Colab and upload `steam_games.csv` to My Drive (or a folder up to three levels deep).
3. In Colab Secrets, add `GOOGLE_API_KEY` using your own Gemini API key and enable notebook access. Never commit the key.
4. Select Runtime > Run all, authorize Drive access, and review the three outputs and recommendation. The game-mode analysis sends five batches to Gemini and requires available API quota. Temporary 503 errors are retried automatically, up to three attempts per batch.

## Example output

Actual results from the provided CSV:

| Genre | Average positive reviews |
| --- | ---: |
| Indie | 89.6% |
| Casual | 88.6% |
| Simulation | 86.7% |

| Price group | Average positive reviews | Games |
| --- | ---: | ---: |
| Paid | 87.5% | 768 |
| Free | 79.0% | 232 |

These are unweighted averages of game-level positive review percentages. Game-mode results from a successful Colab run (100 randomly sampled games, AI-classified):

| Game mode | Average positive reviews | Games |
| --- | ---: | ---: |
| Single-player only | 91.2% | 39 |
| Both | 86.0% | 45 |
| Multiplayer only | 75.8% | 16 |

Single-player-only games averaged 15.4 percentage points higher than multiplayer-only games in this sample. Paid games averaged 8.5 percentage points higher than free games in the full dataset.

**Recommendation:** Start by exploring indie games, consider single-player and paid games, and check individual reviews, preferred game modes, and current prices before choosing. These separate averages do not establish causation or the rating of games combining all three characteristics. Gemini labels can vary or be inaccurate.

## AI Use Disclosure
I used AI tools: Yes

Tools: ChatGPT

What I asked: to draft the notebook's code and text cells from my question, sub-questions, and plan.

What I added, changed, or fixed in the AI's output: chose the user, the decision, and the sub-questions; set the cutoffs (100,000 reviews, 90% positive); checked every result against the data.

What I designed and wrote entirely myself: the project idea and the recommendation.

I understand every line of code I am submitting: Yes

## Author

Johan Jerry — University of Georgia, Terry College of Business
