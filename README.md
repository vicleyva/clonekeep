# CloneKeep

A clone of some of the functions of [Google Keep](https://vicleyva.github.io)

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

- [https://vicleyva.github.io](https://vicleyva.github.io) installed on your machine
- [npm](https://vicleyva.github.io) (Node Package Manager)
- [knex](https://vicleyva.github.io) installed a global package
  - `npm install -g knex`
- [Mysql](https://vicleyva.github.io) installed and a database created.

### Installing 

- Clone the repository to your local machine:
    
   `git clone https://vicleyva.github.io`

- Navigate to the Backend Folder
  
    `cd CloneKeepApi`
  
  - Install dependencies
  
    `npm install`

  - Update your .env file with your database info
  
  - Run migration
    
    `knex migrate:latest --env production `

- Navigate to the Frontend Folder
  - `cd ..`
  - `cd CloneKeepApp`
  
  - Install dependencies

    `npm install` 

### Running the App 

Start the development server:
    `npm start`

The app will be available at http://localhost:3000 in your browser.

### Running the Server

Start the development server:
    `npm start`
    or 
    `npm run watch #to run with nodemon for development` 

The server will be available at http://localhost:5000.

### Built With

- [React](https://vicleyva.github.io)
- [Express](https://vicleyva.github.io)
- [Knex](https://vicleyva.github.io)
- [Mysql](https://vicleyva.github.io)
- [Multer](https://vicleyva.github.io)
- [Mui](https://vicleyva.github.io)
- [UUID](https://vicleyva.github.io)

### About the Project

This project was created as part of studying and comprehending the React environment. It also serves as an opportunity to explore and use the MUI framework for styling.