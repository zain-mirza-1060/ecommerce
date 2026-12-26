# E-commerce Seller Onboarding UI

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A front-end prototype of the onboarding screens for an e-commerce seller: sign up, log in, then upload product images and documents with a live preview. Built with React, React Router and Tailwind CSS.

This is a front-end-only prototype. There is no backend, and login checks a hard-coded demo account.

## Screens

| Route | Screen | What it does |
|---|---|---|
| `/` | Login | Email and password form. Sends you to the upload page on success |
| `/signup` | Sign up | Registration form with required-field and password-match checks |
| `/upload` | Upload | Pick an image or a PDF/DOC file and see a preview before submitting |

Demo login: `abc@gmail.com` / `abc123`

## Running locally

```bash
cd frontend/frontend
npm install
npm start          # http://localhost:3000
```

## Project structure

```
frontend/frontend/
├── public/              # static assets and sample pictures
└── src/
    ├── App.js           # routes
    └── components/
        ├── Login.js
        ├── SignUp.js
        └── Upload.js
```

## License

[MIT](LICENSE)
