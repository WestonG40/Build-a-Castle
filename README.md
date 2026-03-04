# Build a Castle

A small relational database project that models a medieval castle—its rooms, residents, items, and secrets.  
This project is inspired by the **Build a Castle** workshop from freeCodeCamp’s Relational Databases curriculum.

---

## Project overview

The goal of this project is to:

- **Design a relational schema** for a castle world (rooms, characters, items, etc.).
- **Practice SQL** by creating tables, relationships, and constraints.
- **Populate** the database with sample data.
- **Query** the data to answer questions about the castle.

You can treat this as a sandbox for experimenting with SQL design and queries.

---

## Tech stack

- **Database:** PostgreSQL
- **Tools:** psql (PostgreSQL CLI) or any PostgreSQL GUI (e.g., DBeaver, pgAdmin)
- **Language:** SQL

---

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/WestonG40/Build-a-Castle.git
cd Build-a-Castle
CREATE DATABASE castle;
psql -d castle
psql -d castle -f schema.sql
CREATE TABLE room (
  room_id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT
);

CREATE TABLE character (
  character_id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  role TEXT,
  room_id INT REFERENCES room(room_id)
);

CREATE TABLE item (
  item_id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  room_id INT REFERENCES room(room_id),
  owner_id INT REFERENCES character(character_id)
);
-- List all rooms and who is in them
SELECT r.name AS room, c.name AS character
FROM room r
LEFT JOIN character c ON c.room_id = r.room_id
ORDER BY r.name, c.name;

-- Find all items owned by a specific character
SELECT c.name AS owner, i.name AS item
FROM character c
JOIN item i ON i.owner_id = c.character_id
WHERE c.name = 'Sir Lancelot';

-- Count how many characters are in each room
SELECT r.name, COUNT(c.character_id) AS character_count
FROM room r
LEFT JOIN character c ON c.room_id = r.room_id
GROUP BY r.name
ORDER BY character_count DESC;
