# Wanderlust – Travel Listing Application

Wanderlust is a full-stack travel listing web application where users can explore travel accommodations, create their own listings, and share their experiences through reviews.

The application provides user authentication, listing management, image uploads, location-based maps, and review functionality.

**Live Demo:** https://travellisting-x5zp.onrender.com

## Features

- User authentication (Sign up, Login, and Logout)
- Explore all available travel listings
- Create, edit, and delete travel listings
- Upload listing images using Cloudinary
- View listing locations on an interactive Mapbox map
- Add reviews and ratings to listings
- Delete reviews
- Owner-based authorization for listing management
- Flash messages for success and error notifications
- Persistent login sessions using MongoDB

## Tech Stack

### Frontend
- HTML
- CSS
- JavaScript
- EJS
- Bootstrap

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

### Authentication & Session Management
- Passport.js
- Express Session
- Connect-Mongo

### Cloud & APIs
- Cloudinary (Image Uploads)
- Mapbox (Interactive Maps)

### Deployment
- Render
- MongoDB Atlas
- Git & GitHub

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Sim3ran/TravelListing.git

2. Navigate to the project directory:
   cd TravelListing

3. Install dependencies:
   npm install

4. Create a .env file in the root directory and add the following environment variables:
   CLOUD_NAME=your_cloudinary_cloud_name
   CLOUD_API_KEY=your_cloudinary_api_key
   CLOUD_API_SECRET=your_cloudinary_api_secret
   MAP_TOKEN=your_mapbox_token
   ATLASDB_URL=your_mongodb_atlas_connection_string
   SECRET=your_session_secret

5. Start the application:
   node app.js

6. Open your browser and visit:
   http://localhost:8080

## Project Structure

TravelListing/
│
├── controllers/
│   ├── listings.js
│   ├── reviews.js
│   └── users.js
│
├── init/
│   ├── data.js
│   └── index.js
│
├── models/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── public/
│   ├── css/
│   └── js/
│
├── routes/
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── utils/
│   ├── ExpressError.js
│   └── wrapAsync.js
│
├── views/
│   ├── includes/
│   ├── layouts/
│   ├── listings/
│   ├── users/
│   └── error.ejs
│
├── app.js
├── cloudConfig.js
├── middleware.js
├── schema.js
├── package.json
└── package-lock.json

## Application Preview

### Homepage
![Wanderlust Homepage](screenshots/home.png)

### Listing Details
![Listing Details](screenshots/listing-details.png)

### Review Details
![Review Details](screenshots/review-details.png)

### Map View
![Interactive Map](screenshots/map.png)

## Author

**Simran Kumari**

- GitHub: [Sim3ran](https://github.com/Sim3ran)
   