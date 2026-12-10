# Valuation Showdown: IVS 102 and 103 quiz

A game-show quiz on IVS 102 Bases of Value and IVS 103 Valuation Approaches. A bank of 25 fictional cases with two questions each, mostly judgement-based with a few calculations. Every player gets 10 random cases (20 questions) in a random order, with the options shuffled, and a live leaderboard. Every answer shows the relevant IVS clause and a detailed explanation.

## Files

- `index.html`: the whole quiz (questions, scoring, leaderboard).
- `firebase-config.js`: no longer used (kept as a note).
- `firestore.rules`: security rules for the leaderboard database.

## Scoring

- Cases come in a new random order for every attempt, and the four options are shuffled too.
- One mark per correct answer; the first answer on each question is final.
- No time limit, points or streaks.
- The leaderboard keeps each player's best score; ties go to whoever reached it first.

## Live leaderboard

Scores are stored in the Firestore database of the Firebase project `ivs-quiz-leaderboard` (Mumbai, asia-south1). The page reads and writes through Firestore's REST API using only the project ID, so no API key is needed; `firestore.rules` decides what visitors can do: read the board and add one attempt, never edit or delete.

## Publish on GitHub Pages

Settings > Pages > Build and deployment > Deploy from a branch > `main` / root > Save. The site appears at `https://<username>.github.io/<repo>/` within a minute or two.

## Clearing the leaderboard

Delete documents in the `attempts` collection from the Firebase console. The site itself cannot edit or delete scores.

## Limits

Scores are calculated in the browser, so a determined person could post a fake score. The rules cap scores at 20, but this is a study game, not an exam system.
