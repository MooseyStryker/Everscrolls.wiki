<img width="1745" alt="everscrolls_schema" src="https://github.com/MooseyStryker/Everscrolls/assets/143639840/f867b489-ce83-4a62-8740-cdb9a0b568e0">

# Database Schema CRUD Operations

This document outlines the Create, Read, Update, and Delete (CRUD) operations for each table in our database schema.

## Users

- **Create (POST)**: Creates a new user. Returns the new user object.
  - Request Body: `{ username: string, first_name: string, last_name: string, email: string, password: string, role: string }`
  - Response: `{ id: integer, username: string, first_name: string, last_name: string, email: string, role: string, created_at: timestamp }`

- **Read (GET)**: Retrieves a user by ID. Returns the user object.
  - Request Parameter: `id (integer)`
  - Response: `{ id: integer, username: string, first_name: string, last_name: string, email: string, role: string, created_at: timestamp }`

- **Update (PUT)**: Updates a user by ID. Returns the updated user object.
  - Request Body: `{ id: integer, username?: string, first_name?: string, last_name?: string, email?: string, password?: string, role?: string }`
  - Response: `{ id: integer, username: string, first_name: string, last_name: string, email: string, role: string, created_at: timestamp }`

- **Delete (DELETE)**: Deletes a user by ID. Returns a success message.
  - Request Parameter: `id (integer)`
  - Response: `{ message: string }`
## Notebook

- **Create (POST)**: Creates a new notebook. Returns the new notebook object.
  - Request Body: `{ user_id: integer, notebook_name: string }`
  - Response: `{ id: integer, user_id: integer, notebook_name: string, created_at: timestamp, updated_at: timestamp }`

- **Read (GET)**: Retrieves a notebook by ID. Returns the notebook object.
  - Request Parameter: `id (integer)`
  - Response: `{ id: integer, user_id: integer, notebook_name: string, created_at: timestamp, updated_at: timestamp }`

- **Update (PUT)**: Updates a notebook by ID. Returns the updated notebook object.
  - Request Body: `{ id: integer, user_id?: integer, notebook_name?: string }`
  - Response: `{ id: integer, user_id: integer, notebook_name: string, created_at: timestamp, updated_at: timestamp }`

- **Delete (DELETE)**: Deletes a notebook by ID. Returns a success message.
  - Request Parameter: `id (integer)`
  - Response: `{ message: string }`

## Notes

- **Create (POST)**: Creates a new note. Returns the new note object.
  - Request Body: `{ creator_id: integer, notebook_id: integer, title: string, trash: boolean }`
  - Response: `{ id: integer, creator_id: integer, notebook_id: integer, title: string, trash: boolean, created_at: timestamp, updated_at: timestamp }`

- **Read (GET)**: Retrieves a note by ID. Returns the note object.
  - Request Parameter: `id (integer)`
  - Response: `{ id: integer, creator_id: integer, notebook_id: integer, title: string, trash: boolean, created_at: timestamp, updated_at: timestamp }`

- **Update (PUT)**: Updates a note by ID. Returns the updated note object.
  - Request Body: `{ id: integer, creator_id?: integer, notebook_id?: integer, title?: string, trash?: boolean }`
  - Response: `{ id: integer, creator_id: integer, notebook_id: integer, title: string, trash: boolean, created_at: timestamp, updated_at: timestamp }`

- **Delete (DELETE)**: Deletes a note by ID. Returns a success message.
  - Request Parameter: `id (integer)`
  - Response: `{ message: string }`