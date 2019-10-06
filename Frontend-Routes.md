## Frontend Routes
Our components are organized as follows:
- `Root`
  - `App`
    - `NavBar`
    - (main components)

The following routes, defined in `App`, will render components in main component section.
- `/`
  - `Splash`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/feeds`
  - `FeedIndex`
    - `FeedIndexItem`
- `/users/:userId`
  - `ProfileComponent`
  - `FeedIndex`
    - `FeedIndexItem`
- `/feeds/new`
  - `FeedForm`
- `/feeds/:feedId`
  - `FeedShow`
- `/feeds/:feedId/edit`
  - `FeedForm`