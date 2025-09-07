# ConvertPro - Professional PDF Converter Website

A complete, production-ready PDF conversion website with 15 different conversion tools.

## Features

- 15 PDF and file conversion tools
- Professional, responsive design
- Color-coded converter categories
- User authentication interface
- Modern gradient backgrounds and animations
- Mobile-friendly responsive layout

## Deployment Instructions

### Option 1: Static Hosting (Recommended)
1. Upload the contents of the `dist/` folder to your web server
2. Point your domain to the `dist/` folder as the document root
3. Ensure your server supports HTML5 history mode (for single-page applications)

### Option 2: Node.js Server
1. Upload all files to your server
2. Install Node.js (version 18 or higher)
3. Run: `npm install`
4. Run: `npm run build`
5. Serve the `dist/` folder using a static file server

### Server Configuration

#### Apache (.htaccess)
Create a `.htaccess` file in your `dist/` folder:
```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

#### Nginx
Add to your nginx configuration:
```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

## File Structure

```
/
├── dist/                 # Built files (upload this to your server)
│   ├── index.html       # Main HTML file
│   ├── assets/          # CSS and JS files
│   └── vite.svg         # Favicon
├── src/                 # Source files
├── package.json         # Dependencies
└── README.md           # This file
```

## Customization

To customize the website:
1. Edit files in the `src/` folder
2. Run `npm run build` to rebuild
3. Upload the new `dist/` folder to your server

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is ready for commercial use.