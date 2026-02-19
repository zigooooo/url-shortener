# CUT it— URL Shortener

A fast, modern URL shortener web application built with Node.js and MongoDB. Generate short, unique URLs and track visit history with ease.

## Features

✨ **Key Features:**
- 🔗 Generate short, unique URLs instantly
- 📊 Track visit history for each shortened URL
- 🎨 Beautiful, modern dark-themed UI
- ⚡ Fast and responsive
- 🗄️ MongoDB-based persistence
- 💾 RESTful API for URL shortening
- 📱 Fully responsive design

## Tech Stack

- **Backend:** Node.js with Express.js
- **Database:** MongoDB
- **ID Generation:** shortid library
- **Frontend:** HTML5 with modern CSS
- **Dev Tool:** Nodemon for hot reload

## Installation

### Prerequisites

- **Node.js** (v14 or higher)
- **MongoDB** (local instance running on `mongodb://localhost:27017`)
- **npm** or **yarn**

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/url-shortener.git
   cd url-shortener
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Ensure MongoDB is running**
   ```bash
   # On Windows
   mongod
   
   # On macOS/Linux
   mongod
   ```

4. **Start the server**
   ```bash
   # Production
   npm start
   
   # Development (with hot reload)
   npm run dev
   ```

5. **Open in browser**
   Navigate to `http://localhost:8001`

## Usage

### Web Interface

1. Enter your long URL in the input field
2. Click "Shorten"
3. Copy the generated short URL
4. Share and track visits!

### API Endpoints

#### Create a Short URL
```http
POST /url
Content-Type: application/json

{
  "url": "https://example.com/very/long/url/path"
}
```

**Response:**
```json
{
  "id": "abc123xyz"
}
```

#### Redirect to Original URL
```http
GET /:shortId
```

Automatically redirects to the original URL and logs the visit timestamp.

## Project Structure

```
url-shortener/
├── index.js              # Main server file
├── connect.js            # MongoDB connection setup
├── package.json          # Project dependencies
├── controllers/
│   └── url.js           # URL shortening logic
├── models/
│   └── url.js           # MongoDB URL schema
├── routes/
│   └── url.js           # API routes
└── public/
    └── index.html       # Frontend UI
```

## Database Schema

**URL Collection:**
```javascript
{
  shortId: String,           // Unique short ID
  redirectURL: String,       // Original long URL
  visitHistory: Array,       // Array of visit timestamps
  createdAt: Date,          // Creation timestamp
  updatedAt: Date           // Last updated timestamp
}
```

## Environment Configuration

By default, the application connects to:
- **MongoDB:** `mongodb://localhost:27017/short-url`
- **Server Port:** `8001`

To modify these, edit the connection string in `index.js`:
```javascript
connectToMongoDB("mongodb://localhost:27017/short-url")
```

## Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

Created by Nitesh

## Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Enjoy shortening URLs! 🚀**
