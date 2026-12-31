# Tasks Backend — Node.js API

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

A Node.js/Express REST API with JWT authentication, MongoDB, file uploads and Swagger documentation.

## Features

- Layered structure: `controller/`, `models/`, `routes/`, `middlware/`, `util/`
- JWT auth with bcryptjs password hashing
- Request validation with express-validator
- File uploads with multer, email with nodemailer
- Interactive API docs with Swagger UI (`swagger.json`)

## Tech Stack

- Node.js · Express · MongoDB · Mongoose
- JWT · bcryptjs · multer · Swagger

## Getting Started

```bash
npm install
# create a .env with PORT, JWT_SECRET and MONGO_URL (never commit it)
npm start
```

## Status

Learning project (2024).

## Environment

Copy `.env.example` to `.env` (never commit `.env`) and set:

- `PORT` — HTTP port
- `MONGO_URL` — MongoDB connection string
- `JWT_SECRET` — secret used to sign/verify JWTs (required; previously a hard-coded literal, removed 2026-12-31 — rotate it, the old value remains in git history)

> **Security note (2026-12-31):** A hard-coded JWT secret was removed from `controller/auth.js` and `middlware/is-auth.js` and replaced with `process.env.JWT_SECRET`. The old secret, and an earlier MongoDB connection string/JWT secret in a since-deleted `readme.txt`, remain in git history — both must be rotated; deleting files does not purge history. No MongoDB URI or other hard-coded secret was found in the current tree in this check. Verified 2026-12-31: `npm install` succeeds and `node --check` passes on all JS files; the server only starts listening after a MongoDB connection, and no database was available in the polish environment, so it was not run end-to-end.

---

**Author:** [Yahia Omar](https://github.com/yahiaomarab) — Flutter & Applied AI Engineer · [LinkedIn](https://www.linkedin.com/in/yahia-omar-019b70238/)
