# Nest.JS MyCV API

A NestJS REST API for tracking used-car price reports. Users can sign up, sign in, and submit reports describing a vehicle (make, model, year, mileage, location, price). Admins can approve reports, and approved reports are used to estimate the price of a similar vehicle.

## Tech stack

- [NestJS](https://nestjs.com/) 10
- TypeORM + SQLite
- class-validator / class-transformer
- cookie-session
- Jest + Supertest

## Getting started

```bash
npm install
npm run start:dev
```

The server listens on `http://localhost:3000`.

## Environment

Configuration is loaded from `.env.<NODE_ENV>` files. The npm scripts set `NODE_ENV` automatically.

| File               | Purpose                 | Content                |
| ------------------ | ----------------------- | ---------------------- |
| `.env.development` | `start`, `start:dev`    | `DB_NAME=db.sqlite`    |
| `.env.test`        | `test`, `test:e2e`      | `DB_NAME=test.sqlite`  |

## Scripts

| Command             | Description                         |
| ------------------- | ----------------------------------- |
| `npm start`         | Start the app                       |
| `npm run start:dev` | Start in watch mode                 |
| `npm run build`     | Compile to `dist/`                  |
| `npm test`          | Run unit tests                      |
| `npm run test:e2e`  | Run end-to-end tests                |
| `npm run test:cov`  | Run unit tests with coverage        |

## Authentication and roles

Sessions are stored in a cookie. After signup or signin the user id is saved in the session, and a middleware attaches the current user to every request as `req.currentUser`.

- `AuthGuard` — requires a signed-in user.
- `AdminGuard` — requires a signed-in user with `admin: true`.

> **Note:** the `admin` column currently defaults to `true`, so every new user is an admin. Change the default to `false` before using this outside local development.

## API

### Auth and users

| Method | Route           | Description                        | Auth |
| ------ | --------------- | ---------------------------------- | ---- |
| POST   | `/auth/signup`  | Create an account and sign in      |      |
| POST   | `/auth/signin`  | Sign in                            |      |
| POST   | `/auth/signout` | Sign out                           |      |
| GET    | `/auth/whoami`  | Get the current user               | user |
| GET    | `/auth`         | Find users, optional `?email=`     |      |
| GET    | `/auth/:id`     | Get a user by id                   |      |
| PATCH  | `/auth/:id`     | Update a user                      |      |
| DELETE | `/auth/:id`     | Delete a user                      |      |

Request body for signup and signin:

```json
{ "email": "user@example.com", "password": "secret" }
```

### Reports

| Method | Route          | Description                         | Auth  |
| ------ | -------------- | ----------------------------------- | ----- |
| POST   | `/reports`     | Create a new report                 | user  |
| PATCH  | `/reports/:id` | Approve or reject a report          | admin |
| GET    | `/reports`     | Get a price estimate                |       |

#### Create a report

```json
{
  "make": "ford",
  "model": "mustang",
  "year": 1982,
  "mileage": 50000,
  "lng": 45,
  "lat": 45,
  "price": 20000
}
```

Validation rules:

- `year`: 1930–2050
- `mileage`: 0–1,000,000
- `price`: 0–1,000,000
- `lng` / `lat`: valid coordinates

The response includes the report fields, `approved` (defaults to `false`), and `userId`.

#### Approve a report

```json
{ "approved": true }
```

Returns `404` if the report does not exist.

#### Get a price estimate

```
GET /reports?make=ford&model=mustang&year=1981&mileage=20000&lng=45&lat=45
```

All parameters are required. Query values are validated and converted to numbers where needed.

The estimate is the average price of up to 3 matching reports. A report matches when:

- `make` and `model` are equal
- `lng` and `lat` are within ±5 degrees
- `year` is within ±3 years
- the report is approved

Matching reports are ordered by mileage difference. The response has the form:

```json
{ "price": 20000 }
```

If no reports match, `price` is `null`.

Sample requests are in `src/users/requests.http` and `src/reports/requests.http`.

## Project structure

```
src/
├── users/
│   ├── dtos/
│   ├── decorators/     # @CurrentUser()
│   ├── middlewares/    # CurrentUserMiddleware
│   ├── auth.service.ts
│   ├── users.service.ts
│   └── users.controller.ts
├── reports/
│   ├── dtos/           # create, approve, estimate, response
│   ├── report.entity.ts
│   ├── reports.service.ts
│   └── reports.controller.ts
├── guards/             # AuthGuard, AdminGuard
├── interceptors/       # Serialize interceptor
├── app.module.ts
└── main.ts
test/                   # e2e tests
```
