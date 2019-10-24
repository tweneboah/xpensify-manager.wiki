* In the package.json file add this

```js
"scripts": {
    "start": "node app.js",
    "heroku-postbuild": "cd client && npm install --only=dev && npm install && npm run build",
    "server": "nodemon app.js",
    "client": "npm run start --prefix client",
    "dev": "concurrently \" npm run server\" \"npm run client\""
  }
```