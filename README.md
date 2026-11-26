# Personal Profile App

A simple Node.js and Express application that provides profile information through text and JSON endpoints.

## Features

- Express server running on port `3000`
- Welcome message at the root route
- Hobbies and skills information
- JSON profile API
- MIT licensed

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- npm

## Installation

```bash
git clone https://github.com/engapantio/build-a-personal-profile-app.git
cd build-a-personal-profile-app
npm install
```

## Usage

Start the server:

```bash
node server.js
```

Then visit [http://localhost:3000](http://localhost:3000).

## Routes

| Route | Method | Description |
|---|---|---|
| `/` | `GET` | Welcome message |
| `/hobbies` | `GET` | Camper Bot's hobbies |
| `/skills` | `GET` | Camper Bot's skills |
| `/api/profile` | `GET` | Profile information in JSON format |

### Example API response

```json
{
  "name": "Camper Bot",
  "hobbies": ["cycling", "boating", "guitar"],
  "skills": ["JavaScript", "Node.js", "Express.js"]
}
```

## Technologies

- JavaScript
- Node.js
- Express.js
- npm

## License

This project is licensed under the [MIT License](LICENSE).
