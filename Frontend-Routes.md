### Frontend Routes
Trallo components are organized in the following way:
- `Root`
   - `App`
      - `Navbar`
      - (_main component is placed here_)
      - `Footer`

The following routes defined within `App` are going to render components between `Navbar` and `Footer`.

- `/`
  - `BoardIndex`
    - `BoardIndexItem`
- `/login`
  -`SessionForm`
- `/signup`
  - `SessionForm`
- `/boards/new`
  - `BoardForm`
- `/boards/:boardId`
  - `BoardShow`
    - `ListIndex`
      - `ListIndexItem`
        - `CardIndex`
          - `CardIndexItem`
- `/boards/:boardId/edit`
  - `BoardForm`
- `/cards/:cardId`
  - `CardShow`
- `/cards/new`
  - `CardForm`
- `/cards/:cardId/edit`
  - `CardForm`