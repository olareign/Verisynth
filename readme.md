# Verisynth

A back end for issuing and checking digital credentials, such as certificates and degrees. Schools sign up, issue credentials to their students, and anyone can check a credential with its unique ID.

## Features

- Institution sign-up, login and password reset by email.
- Issue a credential to a student and list all credentials a school has issued.
- Upload a credential file, stored on Cloudinary.
- A public route to verify a credential by its unique ID.
- Typed errors and a shared error handler.

## API routes

All routes start with `/api/v1`.

| Method | Route | What it does |
|---|---|---|
| POST | `/institution/register` | Sign up an institution |
| POST | `/institution/login` | Log in |
| PATCH | `/institution/reset-password` | Send a reset PIN by email |
| PATCH | `/institution/input-password` | Set a new password |
| POST | `/institution/issue/credential` | Issue a credential |
| GET | `/institution/get-all-my-credentials` | List issued credentials |
| PATCH | `/institution/upload/credential` | Upload a credential file |
| PATCH | `/verify/credential` | Verify a credential |

## Built with

- TypeScript, Node.js and Express
- MongoDB with Mongoose
- JSON Web Tokens and bcryptjs
- Joi for validation
- Cloudinary for file storage
- SendGrid and Nodemailer for email

## Run it locally

1. Install the dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root with these variables (values not shown):

   ```
   PORT=
   MONGO_URI=
   SECRET=
   EXPIRATION=
   CORS_ORIGIN=
   CLOUDINARY_CLOUD_NAME=
   CLOUDINARY_API_KEY=
   CLOUDINARY_API_SECRET=
   SENDGRID_API_KEY=
   SMTP_USER=
   SMTP_PASS=
   ```

3. Start the dev server:

   ```bash
   npm run dev
   ```

   Or build and run:

   ```bash
   npm start
   ```

## Design notes

The notes below are my early planning notes for the data model and routes.

#institution signup
-institution name = string
-email = string
-password = string
-confirm_password = string

numbers of credentials = string
orgnization profile = string
credentials schemas = string

function {
    crud credentials
}

## credentials
types of credentials: ['basic', 'tertiary', 'vocational']

---schema
-unique__DID: used for verification
-recipient_email = string
-recipient_id = string
-full_name = string
-degree_name = string
-date_awarded = string
-expiry_date: optional
file_string = string

  institution_id: string | ISchool;
  credential_ID: string;
  recipient_email: string;
  recipient_ID: string;
  fullname: string;
  degree_name: string;
  awarded_date: string;
  expiration_date: string;
  file_string: string;

 "build": "npx tsc",
 "start": "node dist/app.js",
 "dev": "nodemon src/app.ts"



    "postinstall": "npm install ts-node",
    "start": "tsc && node dist/src/app.js",
    "dev": "npm-run-all --parallel dev:*",
    "dev:server": "nodemon dist/src/app.js",
    "dev:build": "tsc --watch"

## verification
public route

--- getting the DID as a query
--- recieve file(credentials image) as form data along with the DID