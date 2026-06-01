# Simple Node with Express Server with REST API

[![Build Status](https://travis-ci.org/rwieruch/node-express-server-rest-api.svg?branch=master)](https://travis-ci.org/rwieruch/node-express-server-rest-api) [![Slack](https://slack-the-road-to-learn-react.wieruch.com/badge.svg)](https://slack-the-road-to-learn-react.wieruch.com/) [![Greenkeeper badge](https://badges.greenkeeper.io/rwieruch/node-express-server-rest-api.svg)](https://greenkeeper.io/)

An easy way to get started with a Express server offering a REST API with Node.js. [Read more about it.](https://www.robinwieruch.de/node-express-server-rest-api)

## Features

- Express
- REST API

## Requirements

- [node & npm](https://nodejs.org/en/)
- [git](https://www.robinwieruch.de/git-essential-commands/)

## Installation

- `git clone git@github.com:rwieruch/node-express-server-rest-api.git`
- `cd node-express-server-rest-api`
- `npm install`
- `npm start`
- optional: include _.env_ in your _.gitignore_

### GET Routes

- visit http://localhost:3000
  - /messages
  - /messages/1
  - /users
  - /users/1

### Beyond GET Routes

#### CURL

- Create a message with:
  - `curl -X POST -H "Content-Type:application/json" http://localhost:3000/messages -d '{"text":"Hi again, World"}'`
- Delete a message with:
  - `curl -X DELETE -H "Content-Type:application/json" http://localhost:3000/messages/1`

#### Postman

- Install [Postman](https://www.getpostman.com/apps) to interact with REST API
- Create a message with:
  - URL: http://localhost:3000/messages
  - Method: POST
  - Body: raw + JSON (application/json)
  - Body Content: `{ "text": "Hi again, World" }`
- Delete a message with:
  - URL: http://localhost:3000/messages/1
  - Method: DELETE

# UTS Container REST API - 122203007

## Deskripsi

Project ini merupakan REST API sederhana menggunakan Node.js dan Express yang dijalankan di dalam Docker Container.

Endpoint yang tersedia:

- GET /users
- GET /messages
- GET /session

Aplikasi berjalan pada port 4000.

---

## Cara Build Container

Pastikan Docker Desktop sudah berjalan.

Masuk ke folder project:

```bash
cd uts-container-rest-api-122203007

#Cara Menjalankan Container
Jalankan container dengan perintah:
docker run -d -p 4000:4000 --name uts-rest-api-container uts-rest-api
Cek container yang sedang berjalan:
docker ps
Melihat log container:
docker logs uts-rest-api-container
Menghentikan container:
docker stop uts-rest-api-container
Menghapus container:
docker rm uts-rest-api-container
#Cara Mencoba Service REST API dari Dalam Container
Masuk ke container:
docker exec -it uts-rest-api-container sh
Lalu lakukan request:
curl http://localhost:4000/users
atau
curl http://localhost:4000/messages
atau
curl http://localhost:4000/session
#Cara Mencoba Service REST API dari Luar Container
Buka browser:
http://localhost:4000/users
atau
http://localhost:4000/messages
atau
http://localhost:4000/session
Bisa juga menggunakan Postman.
Contoh:
Method:
GET
URL:
http://localhost:4000/users
Output:
[
  {
    "id": "1",
    "username": "Robin Wieruch"
  },
  {
    "id": "2",
    "username": "Dave Davids"
  }
]

