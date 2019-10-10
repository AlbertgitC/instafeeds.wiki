## Frontend Routes
Our components are organized as follows:
- `Root`
  - `App`
    - `NavBar`
    - (main components)

The following routes, defined in `App`, will render components in main component section.
- `/`
  - `Splash`
  - `FeedIndex`
    - `FeedIndexItem`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/users/:userId`
  - `ProfileComponent`
  - `FeedForm`
  - `FeedIndex`
    - `FeedIndexItem`
- `/:feedId`
  - `FeedShow`
- `/:feedId/edit`
  - `FeedForm`