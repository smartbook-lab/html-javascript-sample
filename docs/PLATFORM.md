# HTML / JavaScript setup

Start with [clone-to-run setup](SETUP.md) for installation, app registration and .env values.

A static HTML page and native browser fetch; the Node backend owns SDK clients.

```sh
npm start
# Open http://localhost:3001
```

The browser loads public/app.js and calls only same-origin /api endpoints. Login is a top-level navigation to /login. The backend exchanges the Smartbook authorization code and replaces the browser session. public/app.js obtains a CSRF token from /api/me and includes it on checkout/logout mutations. Payment JSON is rendered with textContent, not innerHTML; checkout images accept only PNG data URLs.

Host the frontend and backend on one HTTPS origin in production. The backend serves only three allowlisted static files, which avoids arbitrary path serving. Its CSP allows same-origin scripts/styles, PNG data images and no framing. If replacing the UI, preserve these boundaries and do not move SDK credentials into app.js.
