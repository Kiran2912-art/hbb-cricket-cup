# HBB Cricket Cup

Live scoring, fixtures, bracket and leaderboards for the HBB employee cricket tournament.

- **Viewer link:** the site address with nothing after it. Anyone can watch the live scores.
- **Editor link:** the site address plus `?key=<secret>`. Only people with that link can score and change fixtures.

Scores are kept in a Firebase Realtime Database (`config.js`). The database rules only allow writes from people who opened the editor link.
