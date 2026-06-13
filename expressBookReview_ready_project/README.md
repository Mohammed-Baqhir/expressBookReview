# Online Book Review Application

This is a Node.js and Express.js REST API project for an online book review application.

## Features

- Retrieve all books
- Search books by ISBN
- Search books by author
- Search books by title
- Retrieve book reviews
- Register users
- Login users using JWT and session authentication
- Add or modify book reviews for logged-in users
- Delete book reviews for logged-in users
- Async/Promise based routes for concurrent user access

## Install

```bash
npm install
```

## Run

```bash
npm start
```

Server runs on:

```txt
http://localhost:5000
```

## Test Examples

```bash
curl http://localhost:5000/
curl http://localhost:5000/isbn/1
curl http://localhost:5000/author/Chinua%20Achebe
curl http://localhost:5000/title/Things%20Fall%20Apart
curl http://localhost:5000/review/1
```
