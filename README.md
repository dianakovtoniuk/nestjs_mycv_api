# Nest.JS MyCV API

A REST API built with NestJS, TypeORM and SQLite. It covers user accounts, cookie-based sessions and a reports module that is currently a scaffold.

## Tech Stack

- NestJS 10
- TypeScript
- TypeORM with SQLite
- class-validator and class-transformer
- cookie-session
- Jest and Supertest

## Getting Started

### Requirements

- Node.js 18+
- npm

### Installation

```bash
npm install
```

### Running the app

```bash
# development
npm run start

# watch mode
npm run start:dev

# production
npm run build
npm run start:prod
```

The server listens on `http://localhost:3000`. The SQLite database is created automatically as `db.sqlite` in the project root (`synchronize: true`).

## API

All user routes are served under `/auth`.

| Method | Route            | Description                          | Auth required |
| ------ | ---------------- | ------------------------------------ | ------------- |
| POST   | `/auth/signup`   | Create a new user and start session  | No            |
| POST   | `/auth/signin`   | Sign in with email and password      | No            |
| POST   | `/auth/signout`  | End the current session              | No            |
| GET    | `/auth/whoami`   | Get the currently signed in user     | Yes           |
| GET    | `/auth/:id`      | Find a user by id                    | No            |
| GET    | `/auth?email=`   | Find users by email                  | No            |
| PATCH  | `/auth/:id`      | Update a user's email or password    | No            |
| DELETE | `/auth/:id`      | Delete a user                        | No            |

Request body for `signup` and `signin`:

```json
{
  "email": "test@test.com",
  "password": "12345"
}
```

Responses are serialized with `UserDto`, so only `id` and `email` are returned. The password hash is never exposed.

Ready-made requests are available in `src/users/requests.http` (works with the VS Code REST Client extension).

## Project Structure

```
src/
├── main.ts                      # app entry point
├── app.module.ts                # root module, DB config, validation pipe, session middleware
├── guards/
│   └── auth.guard.ts            # blocks requests without a session user
├── interceptors/
│   └── serialize.interceptor.ts # shapes responses using a DTO
├── users/
│   ├── users.controller.ts
│   ├── users.service.ts
│   ├── auth.service.ts          # signup / signin, scrypt password hashing
│   ├── user.entity.ts
│   ├── dtos/
│   ├── decorators/              # @CurrentUser()
│   └── interceptors/            # current-user interceptor
└── reports/                     # reports module (scaffold)
    ├── reports.controller.ts
    ├── reports.service.ts
    └── report.entity.ts
test/
├── app.e2e-spec.ts
└── auth.e2e-spec.ts
```

## Authentication

- Passwords are salted and hashed with `scrypt`; the stored value is `salt.hash`.
- After signup or signin the user id is stored in a signed cookie session.
- `AuthGuard` protects routes that need a signed in user.
- `@CurrentUser()` injects the current user into a route handler.

## Data Models

**User**

| Field    | Type   |
| -------- | ------ |
| id       | number |
| email    | string |
| password | string |

**Report**

| Field | Type   |
| ----- | ------ |
| id    | number |
| price | number |

## Testing

```bash
# unit tests
npm run test

# watch mode
npm run test:watch

# e2e tests
npm run test:e2e

# coverage
npm run test:cov
```

## Scripts

| Script               | Purpose                         |
| -------------------- | ------------------------------- |
| `npm run build`      | Compile the project to `dist/`  |
| `npm run start:dev`  | Run with file watching          |
| `npm run start:prod` | Run the compiled build          |
| `npm run lint`       | Lint and auto-fix               |
| `npm run format`     | Format with Prettier            |

## Status

- Users and authentication: implemented and covered by unit and e2e tests.
- Reports: entity, module, controller and service are created, but no routes or logic yet.
