# CS-465-Full-Stack-Development
# Travlr Getaways - Full Stack Web Application

## Architecture

### Frontend Development Comparison
This project uses two different frontend approaches depending on who is using the site. For the public customer-facing side, the application relies on Express with Handlebars templates (Express HTML) and standard JavaScript. Every time a customer clicks to a new page like `/travel`, Express handles the route, fetches trip data from the API, plugs it into the Handlebars template, and sends a finished HTML page back to the browser. This works well for public pages because the initial load is fast and search engines can easily read the rendered HTML.

For the admin side, I built a single-page application (SPA) with Angular. Instead of asking the server for a brand-new HTML page on every click, the browser loads a single shell and swaps out TypeScript-powered UI components (like the trip listing, trip cards, login form, and edit form) directly inside the browser. Data moves in the background as JSON through Angular services talking to the Express API. While plain Express HTML and Handlebars keep things simple for read-only customer browsing, the Angular SPA is much faster and more responsive when admins are constantly adding, editing, and reviewing trip records.

### Why MongoDB (NoSQL)?
The backend uses MongoDB as a NoSQL database because it fits naturally with JavaScript and the rest of the MEAN stack. MongoDB stores records as flexible JSON-like documents (BSON) instead of rigid relational tables with joins. Since a travel package holds all its details in one self-contained document (code, name, length, start date, resort, price, image, and description), reading and writing trip data through Mongoose is straightforward and fast. It also lets the database stay easy to scale and evolve as new fields or features get added down the road.

## Functionality

### JSON vs. JavaScript
JavaScript is the programming language running across the entire stack, while JSON (JavaScript Object Notation) is strictly a lightweight, text-based data format. JavaScript can contain functions, loops, logic, and variables, whereas JSON only holds key-value pairs, arrays, strings, numbers, and booleans. JSON is what ties the frontend and backend together: MongoDB stores document data, the Express API serializes and sends that data over HTTP as JSON, Handlebars reads it to build customer HTML pages, and Angular consumes it to populate trip cards and forms without reloading the page.

### Refactoring and Reusable UI Components
Throughout building Travlr Getaways, I refactored code several times to make it cleaner and easier to maintain:
* Moving from hardcoded static HTML trip listings to Handlebars templates driven by live JSON data from MongoDB.
* Separating API logic into dedicated Express controllers and routing modules instead of mixing database calls into route definitions.
* Building an injectable `TripDataService` and `AuthenticationService` in Angular so components do not each make their own raw HTTP calls.
* Extracting a central `JwtInterceptor` and registering `withInterceptorsFromDi()` in `app.config.ts` so every protected outgoing request automatically gets the Bearer token attached without duplicating header logic in every service method.

Using reusable UI components in Angular (like `TripCardComponent`, `NavbarComponent`, and the trip form components) cuts down on duplicated HTML and CSS, keeps the layout consistent with Bootstrap across every view, and makes updates much easier since fixing a bug in one component updates it everywhere it is rendered.

## Testing

### Methods, Endpoints, and Security
Working with a RESTful API means understanding how HTTP methods map to specific endpoints and CRUD operations:
* `GET /api/trips` and `GET /api/trips/:tripCode` retrieve public trip data.
* `POST /api/trips` creates a new trip document in MongoDB.
* `PUT /api/trips/:tripCode` updates an existing trip by its unique code.
* `POST /api/register` and `POST /api/login` create and authenticate admin accounts using Passport and salted password hashes.

Testing these endpoints meant verifying the full request-and-response cycle using both Postman and Chrome DevTools. For read operations, I checked that `GET` requests returned `200 OK` with accurate JSON arrays and objects. For write operations (`POST` and `PUT`), testing became more involved once JWT security was added. Protected routes reject requests that are missing a valid `Authorization: Bearer <token>` header with a `401 Unauthorized` response. I had to verify that logging in stored the token in `localStorage`, that CORS headers allowed `PUT`, `POST`, `Content-Type`, and `Authorization` across `localhost:4200` and `localhost:3000`, and that `JwtInterceptor` actually fired on outgoing requests. Checking the DevTools Network tab alongside MongoDB and refreshing the customer-facing `/travel` page confirmed that changes saved securely and persisted in the database.

## Reflection

### Career Growth and Marketable Skills
This course gave me hands-on experience building a complete full stack application from scratch instead of working on isolated scripts or backend-only assignments. Working toward a career as a backend software engineer, getting comfortable designing RESTful APIs, connecting Express to MongoDB through Mongoose schemas, and securing endpoints with Passport and JSON Web Tokens directly strengthens the core skills I will use on the job. I also became much better at debugging real integration issues across multiple layers, from CORS preflight blocks and Express route chaining to Angular dependency injection and HTTP interceptors. Being able to tie database design, API architecture, frontend consumption, and authentication together in one working project makes me a much stronger and more well-rounded candidate.
