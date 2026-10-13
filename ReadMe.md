# epic-reads-api

epic reads api is an application containing JavaScript. The checked-in dependency manifests use Express, MongoDB via Mongoose. Source modules cover `auth.controller`, `book.controller`, `admin.model`, `book.model`, `user.model`, `auth.routes`, `book.routes`.

## Repository layout

- `logs/` — 1 tracked file(s).
- `src/` — 14 tracked file(s); source examples: `src/controllers/v1/users/auth/auth.controller.js`, `src/controllers/v1/users/books/book.controller.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/epic-reads-api.git
cd epic-reads-api
```

### Node package: `package.json`

Use Node.js and npm.

```sh
npm install
```

- `npm run dev` — runs the declared `dev` script (`nodemon src/index.js`).
- `npm run start` — runs the declared `start` script (`node src/index.js`).
- The package test script is a placeholder and exits with an error; it does not run an automated test suite.

## Configuration

The application declares `dotenv`. Review environment-variable references in the source and supply your own local values before starting it. Keep credentials out of Git; do not reuse committed credentials.

## Source entry points

- [src/controllers/v1/users/auth/auth.controller.js](src/controllers/v1/users/auth/auth.controller.js)
- [src/controllers/v1/users/books/book.controller.js](src/controllers/v1/users/books/book.controller.js)
- [src/daos/v1/books/book.dao.js](src/daos/v1/books/book.dao.js)
- [src/index.js](src/index.js)
- [src/middleware/v1/users/authenticate.js](src/middleware/v1/users/authenticate.js)
- [src/models/v1/admin.model.js](src/models/v1/admin.model.js)
- [src/models/v1/book.model.js](src/models/v1/book.model.js)
- [src/models/v1/user.model.js](src/models/v1/user.model.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
