# What Is My IP Address Website

A simple, modern website that displays the visitor's IP address along with additional information like location, ISP, and timezone.

## Features

- Instant IP address detection
- Shows both IPv4 and IPv6 addresses
- Additional information: Location, ISP, Timezone
- Clean, responsive design
- Works on all modern browsers
- No backend required - uses public IP APIs

## How to Run

### Option 1: Python (Recommended)
```bash
python3 server.py
```
This will automatically open the website in your browser.

### Option 2: Node.js
```bash
npm start
```

### Option 3: Direct File
Simply open `index.html` directly in your browser.

## How It Works

The website uses public IP detection APIs to fetch the visitor's IP address:
- Primary: ipapi.co (provides additional geolocation data)
- Fallback: api.ipify.org (basic IP detection)

## Deploy to Production

To deploy this website:
1. Upload the `index.html` file to any static hosting service (GitHub Pages, Netlify, Vercel, etc.)
2. No server-side code or configuration needed
3. The website works entirely in the browser

## License

MIT