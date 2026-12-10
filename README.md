# Valuation Showdown: IVS 102 quiz

A game-show quiz on IVS 102 Bases of Value: 10 fictional cases, 20 multiple-choice questions, speed bonuses, streak multipliers and a live leaderboard. Every answer shows the relevant IVS clause and a detailed explanation.

## Files

- `index.html`: the whole quiz (questions, scoring, leaderboard).
- `firebase-config.js`: no longer used (kept as a note).
- `firestore.rules`: security rules for the leaderboard database.

## Scoring

- +100 for each correct answer; the first tap is final.
- Speed bonus up to +50, falling to zero over 60 seconds per question.
- Streak multiplier: x1.5 from three correct in a row, x2 from five.
- The leaderboard keeps each player's best run; ties go to the faster time.

## Live leaderboard

Scores are stored in the Firestore database of the Firebase project `ivs-quiz-leaderboard` (Mumbai, asia-south1). The page reads and writes through Firestore's REST API using only the project ID, so no API key is needed; `firestore.rules` decides what visitors can do: read the board and add one attempt, never edit or delete.

## Publish on GitHub Pages

Settings > Pages > Build and deployment > Deploy from a branch > `main` / root > Save. The site appears at `https://<username>.github.io/<repo>/` within a minute or two.

## Clearing the leaderboard

Delete documents in the `attempts` collection from the Firebase console. The site itself cannot edit or delete scores.

## Limits

Scores are calculated in the browser, so a determined person could post a fake score. The rules cap scores at the maximum possible, but this is a study game, not an exam system.
