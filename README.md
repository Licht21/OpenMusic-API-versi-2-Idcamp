# OpenMusic API - Version 2

OpenMusic API Version 2 is a RESTful backend for managing music albums, songs, users, playlists, collaborations, and playlist activity history. The application is built with JavaScript and Node.js using Hapi and PostgreSQL.

## Features

- Create, retrieve, update, and delete albums.
- Create, retrieve, update, and delete songs.
- Retrieve an album with the songs associated with it.
- Search songs by title and/or performer.
- Register users and securely store hashed passwords with bcrypt.
- Authenticate users with access tokens and refresh tokens.
- Create and delete playlists.
- Add and remove songs from playlists.
- Share playlists with collaborating users.
- Record and retrieve playlist add/delete activities.
- Validate request payloads with Joi.
- Enforce JWT authentication and playlist ownership or collaborator access.
- Return consistent success, client error, and server error responses.

## Authentication

The API uses Hapi JWT authentication:

- `POST /users` registers a user.
- `POST /authentications` verifies a username and password, then returns an access token and refresh token.
- `PUT /authentications` verifies a refresh token and creates a new access token.
- `DELETE /authentications` removes a refresh token.

Protected playlist, collaboration, and activity endpoints require:

```text
Authorization: Bearer <accessToken>
```

Refresh tokens are stored in the `authentications` PostgreSQL table.

## Database

Database migrations create:

- `albums` for album records.
- `musics` for song records.
- `users` for registered users and hashed passwords.
- `playlist` for user-owned playlists.
- `playlist_musics` for songs contained in playlists.
- `collaborations` for shared playlist access.
- `playlist_music_activities` for song add/delete activity history.
- `authentications` for valid refresh tokens.

Generated IDs use descriptive prefixes such as `album-`, `song-`, `user-`, `playlist-`, and `activities-`.

## API Endpoints

### Albums

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/albums` | Create an album |
| `GET` | `/albums/{id}` | Get an album and its songs |
| `PUT` | `/albums/{id}` | Update an album |
| `DELETE` | `/albums/{id}` | Delete an album |

### Songs

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/songs` | Create a song |
| `GET` | `/songs` | Get all or filtered songs |
| `GET` | `/songs/{id}` | Get a song by ID |
| `PUT` | `/songs/{id}` | Update a song |
| `DELETE` | `/songs/{id}` | Delete a song |

Song filtering supports `title` and `performer` query parameters:

```text
GET /songs?title=open
GET /songs?performer=artist
GET /songs?title=open&performer=artist
```

### Users and Authentications

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/users` | Register a user |
| `POST` | `/authentications` | Log in and receive tokens |
| `PUT` | `/authentications` | Refresh an access token |
| `DELETE` | `/authentications` | Remove a refresh token |

### Playlists

All playlist endpoints require JWT authentication.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/playlists` | Create a playlist |
| `GET` | `/playlists` | Get owned and collaborated playlists |
| `DELETE` | `/playlists/{id}` | Delete an owned playlist |
| `POST` | `/playlists/{id}/songs` | Add a song to a playlist |
| `GET` | `/playlists/{id}/songs` | Get playlist details and songs |
| `DELETE` | `/playlists/{id}/songs` | Remove a song from a playlist |
| `GET` | `/playlists/{id}/activities` | Get playlist activity history |

### Collaborations

Collaboration endpoints require JWT authentication. Only the playlist owner may add or remove collaborators.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/collaborations` | Add a user to a playlist |
| `DELETE` | `/collaborations` | Remove a user from a playlist |

## Project Structure

- `src/server.js` configures Hapi, JWT authentication, plugins, CORS, and global error responses.
- `src/api` contains routes and handlers for albums, songs, users, authentications, playlists, collaborations, and activities.
- `src/services/postgres` contains PostgreSQL queries and business logic.
- `src/validator` validates request payloads with Joi.
- `src/tokenize/TokenManager.js` generates and verifies JWT access and refresh tokens.
- `src/exceptions` defines client, authentication, authorization, invariant, and not-found errors.
- `migrations` contains PostgreSQL table creation and rollback scripts.

## Setup

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
HOST=localhost
PORT=5000

PGHOST=localhost
PGPORT=5432
PGDATABASE=openmusic
PGUSER=postgres
PGPASSWORD=your-password

ACCESS_TOKEN_KEY=your-access-token-key
REFRESH_TOKEN_KEY=your-refresh-token-key
ACCESS_TOKEN_AGE=1800
```

Run all migrations:

```bash
npm run migrate up
```

Start the server:

```bash
npm run start:dev
```

Or start it without Nodemon:

```bash
npm start
```

## Scripts

```bash
npm start             # Start the server
npm run start:dev     # Start with Nodemon
npm run lint          # Lint and fix source files
npm run migrate up    # Apply database migrations
npm run migrate down  # Roll back database migrations
```

## Dependencies

- **Hapi**: HTTP server and plugin-based routing
- **Hapi JWT**: access-token authentication
- **PostgreSQL and `pg`**: database storage and SQL queries
- **bcrypt**: password hashing and verification
- **Joi**: request payload validation
- **Nano ID**: unique resource IDs
- **dotenv**: environment variable loading
- **node-pg-migrate**: database migrations
- **Nodemon**: development server reloads
