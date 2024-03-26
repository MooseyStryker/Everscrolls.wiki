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