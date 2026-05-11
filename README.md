# Zookeeper API

A RESTful API and static web server for managing zoo animals and zookeepers. Built with Express.js, this application serves a frontend interface and provides endpoints to retrieve, filter, and add animal data.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
  - [GET /api/animals](#get-apianimals)
  - [GET /api/animals/:id](#get-apianimalsid)
  - [POST /api/animals](#post-apianimals)
- [Frontend Routes](#frontend-routes)
- [Project Structure](#project-structure)
- [Data Format](#data-format)
- [License](#license)

## Features

- Serve static HTML, CSS, and client-side JavaScript files
- RESTful API endpoints to retrieve and add animal records
- Query parameter filtering by diet, species, name, and personality traits
- Persistent data storage using a JSON file
- Input validation for new animal records
- Modular routing with Express Router

## Tech Stack

- **Node.js** – JavaScript runtime
- **Express.js** – Web framework
- **File system (fs)** – Persistent data storage

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd zookeeper-api

Install dependencies:
npm install express

Ensure the following directory structure exists with a data/animals.json file (see Data Format).

Usage

Start the server:
node server.js

The server will run on http://localhost:3001 by default (or the port specified by PORT environment variable).

Open your browser to http://localhost:3001 to view the frontend interface.
API Endpoints

All API routes are prefixed with /api.
GET /api/animals

Returns a list of all animals. Supports query parameters for filtering.

Query Parameters:
Parameter	Type	Description
diet	string	Filter by diet (e.g., herbivore, carnivore)
species	string	Filter by species (e.g., lion, elephant)
name	string	Filter by exact name match
personalityTraits	string or array	Filter by personality trait (e.g., playful, calm)


Example Request:
GET /api/animals?diet=herbivore&personalityTraits=friendly

Example Response:
[
  {
    "id": "2",
    "name": "Ellie",
    "species": "elephant",
    "diet": "herbivore",
    "personalityTraits": ["gentle", "friendly"]
  }
]


GET /api/animals/:id

Returns a single animal by its ID.

Example Request:
GET /api/animals/0

Example Response:
{
  "id": "0",
  "name": "Leo",
  "species": "lion",
  "diet": "carnivore",
  "personalityTraits": ["brave", "majestic"]
}

If no animal with the given ID is found, responds with 404.

POST /api/animals

Adds a new animal to the collection. The server automatically assigns an id.

Request Body (JSON):
Field	Type	Required	Description
name	string	Yes	Animal's name
species	string	Yes	Animal's species
diet	string	Yes	herbivore, carnivore, or omnivore
personalityTraits	array	Yes	Array of strings (e.g., ["calm"])

Example Request:
POST /api/animals
Content-Type: application/json

{
  "name": "Kai",
  "species": "giraffe",
  "diet": "herbivore",
  "personalityTraits": ["tall", "gentle"]
}

Example Request:
{
  "id": "5",
  "name": "Kai",
  "species": "giraffe",
  "diet": "herbivore",
  "personalityTraits": ["tall", "gentle"]
}

Frontend Routes

The following routes serve static HTML files from the public/ directory:
Route	File Served
/	public/index.html
/animals	public/animals.html
/zookeepers	public/zookeepers.html

A catch-all route (/*path) serves public/index.html to support client-side routing.


Project Structure
.
├── server.js                # Main entry point (configures middleware and routes)
├── routes/
│   ├── apiRoutes.js         # API route handlers (animals endpoints)
│   └── htmlRoutes.js        # HTML/static route handlers
├── data/
│   └── animals.json         # JSON file storing all animal records
├── public/
│   ├── index.html           # Homepage
│   ├── animals.html         # Animals listing page
│   ├── zookeepers.html      # Zookeepers page
│   └── (other static assets: CSS, JS, images)
└── package.json


Data Format

The data/animals.json file follows this structure:
{
  "animals": [
    {
      "id": "0",
      "name": "Leo",
      "species": "lion",
      "diet": "carnivore",
      "personalityTraits": ["brave", "majestic"]
    }
  ]
}


