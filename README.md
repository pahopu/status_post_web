# Status Post Web

A small social status-post web client built with Vue 3, talking to a GraphQL backend.

## Overview

This repository contains only the front end. Users sign up or log in, post short statuses with an optional image, and comment on posts. The backend it was written against was maintained by someone else and is no longer running, so the app cannot be run end to end (see Notes and limitations).

## Tech stack

- Vue 3, Vite, TypeScript configuration, Vue Router, Pinia
- Apollo Client with Vue Apollo and GraphQL
- Firebase Authentication
- Tailwind CSS
- Vitest, ESLint, Prettier

## Features

- Sign up, log in and log out, with automatic logout when the token expires
- Feed of all posts and a "My Posts" page
- Post detail page
- Create a post with text and an optional image (file picker or drag and drop)
- Delete your own posts; hide other users' posts from the current view
- Add, edit and delete comments; post owners can delete comments on their posts
- View other users' profiles
- Edit your profile and upload an avatar
- Change password

## Expected backend

`src/apollo-client.ts` points to a GraphQL endpoint at `http://localhost:8080/v1/graphql`. The request headers and query shapes follow Hasura conventions. The server needs:

- Queries for `posts` (with `post_comments`) and `account`
- Mutations `register`, `login`, `change_password`, `post_create` and `Uploadprofile`
- Insert, update and delete mutations for comments, posts and accounts as used in `src/api`

Login first signs in with Firebase Authentication (email and password), sends the Firebase ID token in the `x-hasura-firebase-token` header, then uses the access token returned by the backend as a bearer token. The Firebase project configuration is in `src/stores/auth/index.ts`.

## Project structure

```
src/
  api/         GraphQL queries and mutations
  components/  layout, post, user and UI components
  pages/       route views (auth, posts, user)
  router/      routes and auth guards
  stores/      Pinia stores (auth, posts, users)
  utils/       JWT payload decoding
  assets/      icons and images
```

## Getting started

### Prerequisites

- Node.js 18 or 20 and later, with npm

### Install and run

```bash
git clone https://github.com/pahopu/status_post_web.git
cd status_post_web
npm install
npm run dev
```

### Build, test and lint

```bash
npm run build       # type check and production build
npm run build-only  # production build without the type check
npm run test:unit   # Vitest
npm run lint        # ESLint, fixes files in place
```

## Notes and limitations

- The GraphQL backend was maintained by someone else and is no longer running, and it is not part of this repository. The app cannot be run end to end; the dev server only serves the client.
- `npm run build` currently fails at the type-check step with TypeScript errors in the Pinia stores. `npm run build-only` succeeds.
- `npm run test:unit` currently fails: the only spec is a leftover template test that imports a `HelloWorld.vue` component which does not exist.
- Posts can be created and deleted, but not edited.
- Images are sent to the backend as base64 data URLs.
- Tokens are stored in `localStorage`.
