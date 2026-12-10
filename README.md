# Valuation Showdown: IVS 102 quiz

A game-show quiz on IVS 102 Bases of Value: 10 fictional cases, 20 multiple-choice questions, speed bonuses, streak multipliers and a live leaderboard. Every answer shows the relevant IVS clause and a detailed explanation.

## Files

- `index.html`: the whole quiz (questions, scoring, leaderboard).
- `firebase-config.js`: paste your Firebase config here to switch on the live leaderboard.
- `firestore.rules`: security rules for the leaderboard database.

## Scoring

- +100 for each correct answer; the first tap is final.
- Speed bonus up to +50, falling to zero over 60 seconds per question.
- Streak multiplier: x1.5 from three correct in a row, x2 from five.
- The leaderboard keeps each player's best run; ties go to the faster time.

## Switch on the live leaderboard (about 10 minutes, free)

1. Go to https://console.firebase.google.com and create a project (Google Analytics not needed).
2. Build > Firestore Database > Create database. Choose a location (eg asia-south1, Mumbai) and start in production mode.
3. In Firestore > Rules, replace the rules with the contents of `firestore.rules` and click Publish.
4. Project settings > General > Your apps > add a Web app (no hosting needed). Copy the `firebaseConfig` object.
5. Paste it into `firebase-config.js` as `window.FIREBASE_CONFIG = { ... };` and commit.

## Publish on GitHub Pages

Settings > Pages > Build and deployment > Deploy from a branch > `main` / root > Save. The site appears at `https://<username>.github.io/<repo>/` within a minute or two.

## Clearing the leaderboard

Delete documents in the `attempts` collection from the Firebase console. The site itself cannot edit or delete scores.

## Limits

Scores are calculated in the browser, so a determined person could post a fake score. The rules cap scores at the maximum possible, but this is a study game, not an exam system.
