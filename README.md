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

---

**Author:** [Yahia Omar](https://github.com/yahiaomarab) — Flutter & Applied AI Engineer · [LinkedIn](https://www.linkedin.com/in/yahia-omar-169830284/)
