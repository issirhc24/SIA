# Movie Catalog API

A REST API for a movie catalog, built with Node.js, Express, Firebase Admin SDK, and Cloud Firestore. It supports movies, actors, directors, genres, reviews, and Firebase Authentication token verification.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Setup](#setup)
- [Configuration](#configuration)
- [Run the API](#run-the-api)
- [Authentication](#authentication)
- [API overview](#api-overview)
- [Movie API](#movie-api)
- [Actor, director, genre, and review APIs](#actor-director-genre-and-review-apis)
- [Responses and errors](#responses-and-errors)
- [Firestore data](#firestore-data)
- [Movie ID migration](#movie-id-migration)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)

## Features

- Public read endpoints for catalog records.
- Firebase ID token authentication for the current-user endpoint and all create, update, and delete operations.
- Firestore storage for movies, actors, directors, genres, and reviews.
- Numeric movie document IDs that use the lowest available positive integer. Deleting a movie frees its ID for reuse.
- Automatic `createdAt`, `updatedAt`, and `createdBy` fields on new records.

## Requirements

- Node.js 20 or newer.
- A Firebase project with Cloud Firestore enabled.
- A Firebase Admin service-account JSON file.
- Firebase Authentication enabled for the sign-in method used by your client.

## Setup

Install dependencies from the project directory:

```bash
npm install
```

Create a local environment file by copying `.env.example` to `.env`:

```bash
# macOS / Linux
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```

Place your Firebase Admin service-account JSON at:

```text
credentials/serviceAccountKey.json
```

Alternatively, set `FIREBASE_SERVICE_ACCOUNT` to the path of the JSON file. The path is resolved from the directory where the API process starts.

> **Keep the service-account key private.** Never commit it, send it to a browser, or include it in screenshots. The `credentials/*.json` and `.env` files are ignored by Git. If a key is exposed, revoke it in Google Cloud IAM and create a replacement.

## Configuration

The `.env.example` file contains:

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3001` | Port used by the API server. |
| `CORS_ORIGIN` | `*` | Allowed browser origin. Use `*` for any origin or set one specific origin. |
| `FIREBASE_SERVICE_ACCOUNT` | `./credentials/serviceAccountKey.json` | Path to the Firebase Admin service-account JSON. |

The API loads `.env` when started with `npm start` or `npm run dev`.

## Run the API

Start the server:

```bash
npm start
```

For development with Node's watch mode:

```bash
npm run dev
```

The default base URL is `http://localhost:3001`. Check that the server is responding:

```bash
curl http://localhost:3001/api/health
```

Expected response:

```json
{
  "success": true,
  "service": "movie-catalog-api"
}
```

Run the project's JavaScript syntax checks with:

```bash
npm run check
```

## Authentication

Read/list endpoints are public. `/api/auth/me` and all `POST`, `PATCH`, and `DELETE` endpoints require a Firebase Authentication **ID token** from a signed-in user.

Send the token in the `Authorization` header:

```http
Authorization: Bearer <FIREBASE_ID_TOKEN>
```

The token is not the Firebase Admin service-account JSON and is not the Firebase Web API key. The API verifies the ID token with Firebase Admin and uses its `uid` as `createdBy` for new records.

Example current-user request:

```bash
curl http://localhost:3001/api/auth/me \
  -H "Authorization: Bearer YOUR_FIREBASE_ID_TOKEN"
```

## API overview

All endpoints return JSON. The base path is `/api`.

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/health` | Public | Check API status. |
| `GET` | `/api/auth/me` | Required | Return the verified Firebase user. |
| `GET` | `/api/movies` | Public | List movies. Supports `genreId` and `directorId` query filters. |
| `GET` | `/api/movies/:id` | Public | Get one movie. |
| `POST` | `/api/movies` | Required | Add a movie with the lowest available numeric ID. |
| `PATCH` | `/api/movies/:id` | Required | Update a movie. |
| `DELETE` | `/api/movies/:id` | Required | Delete a movie and free its numeric ID. |
| `GET` | `/api/actors` | Public | List actors. |
| `GET` | `/api/actors/:id` | Public | Get one actor. |
| `POST` | `/api/actors` | Required | Add an actor. |
| `PATCH` | `/api/actors/:id` | Required | Update an actor. |
| `DELETE` | `/api/actors/:id` | Required | Delete an actor. |
| `GET` | `/api/directors` | Public | List directors. |
| `GET` | `/api/directors/:id` | Public | Get one director. |
| `POST` | `/api/directors` | Required | Add a director. |
| `PATCH` | `/api/directors/:id` | Required | Update a director. |
| `DELETE` | `/api/directors/:id` | Required | Delete a director. |
| `GET` | `/api/genres` | Public | List genres. |
| `GET` | `/api/genres/:id` | Public | Get one genre. |
| `POST` | `/api/genres` | Required | Add a genre. |
| `PATCH` | `/api/genres/:id` | Required | Update a genre. |
| `DELETE` | `/api/genres/:id` | Required | Delete a genre. |
| `GET` | `/api/reviews` | Public | List reviews. |
| `GET` | `/api/reviews/:id` | Public | Get one review. |
| `POST` | `/api/reviews` | Required | Add a review. |
| `PATCH` | `/api/reviews/:id` | Required | Update a review. |
| `DELETE` | `/api/reviews/:id` | Required | Delete a review. |

The API currently does not provide pagination. List endpoints return all matching records.

## Movie API

### Add a movie

Request:

```bash
curl -X POST http://localhost:3001/api/movies \
  -H "Authorization: Bearer YOUR_FIREBASE_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Finding Nemo",
    "description": "A clownfish named Marlin crosses the ocean with Dory to find his son, Nemo.",
    "releaseYear": 2003,
    "genreIds": ["3"],
    "directorId": "3",
    "duration": 100,
    "recievedOscar": true,
    "posterURL": ""
  }'
```

Do not include `id`, `movieID`, `createdBy`, `createdAt`, or `updatedAt` in the request. The API assigns the document ID, authenticated user, and timestamps. Use the IDs that actually exist in your `genres` and `directors` collections for `genreIds` and `directorId`.

Example success response (the assigned ID depends on IDs already in Firestore):

```json
{
  "success": true,
  "data": {
    "id": "5",
    "title": "Finding Nemo",
    "description": "A clownfish named Marlin crosses the ocean with Dory to find his son, Nemo.",
    "releaseYear": 2003,
    "genreIds": ["3"],
    "directorId": "3",
    "duration": 100,
    "recievedOscar": true,
    "posterURL": "",
    "createdBy": "FIREBASE_USER_UID",
    "createdAt": "ISO-8601 timestamp",
    "updatedAt": "ISO-8601 timestamp"
  }
}
```

### Movie fields

| Field | Type | Required | Rules / notes |
|---|---|---:|---|
| `title` | string | Yes | Must contain at least one non-whitespace character. The API trims it. |
| `description` | string | No | Optional description. |
| `releaseYear` | integer | No | Must be between `1888` and `2100`. |
| `genreIds` | array of strings | No | Preferred genre field; each ID must be a string. Duplicates are removed. |
| `genreId` | string | No | Legacy single-genre input; normalized to `genreIds` if `genreIds` is omitted. |
| `directorId` | string | No | Director document ID. |
| `duration` | number | No | Movie duration in minutes, if supplied. |
| `rating` | number | No | Must be between `0` and `10`. |
| `posterURL` | string | No | Poster image URL. |
| `trailerURL` | string | No | Trailer URL. |
| Other fields | any Firestore-supported value | No | Additional request fields are stored as provided. |

`createdBy`, `createdAt`, and `updatedAt` are set by the API. Firestore document IDs are strings, so numeric movie IDs appear in JSON as strings such as `"5"`.

### List and filter movies

```bash
# List all movies
curl http://localhost:3001/api/movies

# Filter by genre document ID
curl "http://localhost:3001/api/movies?genreId=3"

# Filter by director document ID
curl "http://localhost:3001/api/movies?directorId=3"
```

The list response includes `count` and a `data` array. Each item includes its Firestore document ID as `id`.

### Get, update, and delete a movie

```bash
# Get movie 5
curl http://localhost:3001/api/movies/5

# Update movie 5
curl -X PATCH http://localhost:3001/api/movies/5 \
  -H "Authorization: Bearer YOUR_FIREBASE_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"rating": 8.5}'

# Delete movie 5
curl -X DELETE http://localhost:3001/api/movies/5 \
  -H "Authorization: Bearer YOUR_FIREBASE_ID_TOKEN"
```

Deleting a movie does not automatically delete its reviews. Review documents that refer to the deleted movie remain in Firestore unless you delete them separately.

## Actor, director, genre, and review APIs

Actors, directors, genres, and reviews use the same collection endpoints:

- `GET /api/{collection}` — list all records.
- `GET /api/{collection}/:id` — get one record.
- `POST /api/{collection}` — create a record (authentication required).
- `PATCH /api/{collection}/:id` — update a record (authentication required).
- `DELETE /api/{collection}/:id` — delete a record (authentication required).

Non-movie document IDs are generated by Firestore. Create requests require these fields:

| Collection | Required fields | Example body |
|---|---|---|
| `actors` | `name` | `{"name":"Ellen DeGeneres"}` |
| `directors` | `name` | `{"name":"Andrew Stanton"}` |
| `genres` | `name` | `{"name":"Animation"}` |
| `reviews` | `movieId`, `comment` | `{"movieId":"5","comment":"A great family film.","rating":5,"userName":"Alex"}` |

Example create request:

```bash
curl -X POST http://localhost:3001/api/genres \
  -H "Authorization: Bearer YOUR_FIREBASE_ID_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Animation"}'
```

Resource updates require at least one field. The API adds `updatedAt` when a record changes. Resource records are not otherwise restricted to a fixed schema.

## Responses and errors

Successful responses include `"success": true`. List responses use `count` and `data`; single-record responses use `data`.

Common status codes:

| Status | Meaning |
|---:|---|
| `200` | Read, update, or delete succeeded. |
| `201` | Record created. |
| `400` | Invalid input or missing required fields. |
| `401` | Missing, invalid, or expired Firebase ID token. |
| `404` | Record or route not found. |
| `500` | Unexpected server error. Check the API server logs. |

Example validation error:

```json
{
  "success": false,
  "errors": [
    "title must be a non-empty string"
  ]
}
```

The API accepts JSON request bodies up to 1 MB.

## Firestore data

The API uses these collections:

| Collection | Purpose | Document IDs |
|---|---|---|
| `movies` | Movie catalog records. | Positive numeric strings allocated by the API. |
| `actors` | Actor records. | Firestore-generated IDs. |
| `directors` | Director records. | Firestore-generated IDs. |
| `genres` | Genre records. | Firestore-generated IDs. |
| `reviews` | Movie reviews; `movieId` stores the movie document ID. | Firestore-generated IDs. |
| `_catalogMetadata` | Internal state used to coordinate movie ID allocation. | Internal fixed document. |

The movie allocator selects the smallest unused positive integer. For example, if IDs `1` through `8` and `10` exist, the next movie receives ID `9`. Allocation and deletion use Firestore transactions so concurrent API requests coordinate. This scans the movie collection when adding a movie; it is intended for a catalog of ordinary application scale.

## Movie ID migration

Existing movies created before numeric allocation may still have Firestore-generated IDs. The API does not rewrite these automatically. To convert them:

1. Back up the Firestore database.
2. Stop movie writes while migration runs.
3. Preview the plan:

   ```bash
   npm run migrate:movie-ids
   ```

4. If the plan is correct, apply it:

   ```bash
   npm run migrate:movie-ids -- --apply
   ```

5. Restart the updated API and refresh clients that cache movie IDs.

The migration preserves existing canonical numeric IDs and updates matching `reviews.movieId` references. It cannot update references stored outside the `reviews` collection. The migration uses the Firebase credentials configured for the script; set `FIREBASE_SERVICE_ACCOUNT` in the process environment if you use a non-default key path. Movies with more than 497 matching review documents need a separate/manual migration because those references cannot fit in one atomic Firestore transaction.

## Project structure

```text
.
├── credentials/                 # Private Firebase service-account JSON
├── scripts/
│   └── migrateMovieIds.js       # Dry-run / opt-in movie ID migration
├── src/
│   ├── config/firebase.js       # Firebase Admin initialization
│   ├── controllers/             # HTTP request handlers
│   ├── middleware/              # Authentication and error handling
│   ├── routes/                  # Express route definitions
│   ├── services/                # Shared Firestore repository
│   └── utils/                   # Async route helper
├── .env.example
├── package.json
└── server.js
```

## Troubleshooting

### Firebase service-account file was not found

Confirm that `credentials/serviceAccountKey.json` exists or that `FIREBASE_SERVICE_ACCOUNT` points to the JSON file. Start the API from the project directory when using the default relative path.

### A write returns `401`

Use a current Firebase Authentication ID token in `Authorization: Bearer ...`. A service-account key and a Firebase Web API key are not ID tokens.

### A movie returns `400`

Check that `title` is a non-empty string, `releaseYear` is an integer from 1888–2100, `rating` is between 0 and 10, and each `genreIds` item is a string.

### A record returns `404`

Check the collection name and document ID. Movie IDs are strings in URLs, for example `/api/movies/5`.
