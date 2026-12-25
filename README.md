# Week 2 - Node & Express API

By Albert Adu

## How to run
1. `npm install`
2. Create `.env` file with `PORT=3000`
3. `npm start`
4. Open http://localhost:3000

## Routes
- `GET /` - Serves public/index.html - "My Week 2 API!"
- `POST /user` - Body: `{ "name": "Albert", "email": "albert@gmail.com" }`
  Returns: `{ "message": "Hello, Albert!", "email": "albert@gmail.com" }`
- `GET /user/:id` - Example: `/user/5` returns "User 5 profile"

## Bonus
- Custom middleware logs every request
- Uses dotenv for PORT
