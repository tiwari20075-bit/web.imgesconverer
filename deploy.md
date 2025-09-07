# Deployment Guide for ConvertPro

## Quick Start - Upload to Your Server

1. **Download the built files**: The `dist/` folder contains everything you need
2. **Upload to your web server**: Copy all contents of `dist/` to your server's public folder
3. **Configure your domain**: Point your domain to the uploaded folder

## Detailed Steps

### Step 1: Prepare Your Files
The `dist/` folder contains:
- `index.html` - Main page
- `assets/` folder - CSS and JavaScript files
- `vite.svg` - Favicon

### Step 2: Upload to Your Server
Using FTP, cPanel File Manager, or SSH:
1. Connect to your web server
2. Navigate to your domain's public folder (usually `public_html/` or `www/`)
3. Upload ALL contents from the `dist/` folder
4. Ensure file permissions are set correctly (644 for files, 755 for folders)

### Step 3: Configure Your Web Server

#### For Apache Servers:
Create `.htaccess` file in your public folder:
```apache
Options -MultiViews
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.html [QSA,L]
```

#### For Nginx Servers:
Add to your server configuration:
```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

### Step 4: Test Your Website
1. Visit your domain in a web browser
2. Test different converter cards to ensure they load properly
3. Check mobile responsiveness

## Popular Hosting Providers

### Shared Hosting (Beginner-friendly)
- **Hostinger**: Upload to `public_html/`
- **Bluehost**: Upload to `public_html/`
- **GoDaddy**: Upload to `public_html/`
- **Namecheap**: Upload to `public_html/`

### Cloud Hosting (Advanced)
- **Netlify**: Drag and drop the `dist/` folder
- **Vercel**: Connect your GitHub repository
- **AWS S3**: Upload as static website
- **Google Cloud Storage**: Configure as static website

### VPS/Dedicated Servers
1. Install a web server (Apache/Nginx)
2. Upload files to `/var/www/html/` or your configured document root
3. Configure virtual hosts for your domain

## SSL Certificate (HTTPS)
Most hosting providers offer free SSL certificates. Enable HTTPS for:
- Better security
- Improved SEO rankings
- Professional appearance

## Performance Optimization
- Enable gzip compression on your server
- Set proper cache headers for static assets
- Use a CDN for faster global loading

## Troubleshooting

### Common Issues:
1. **404 errors**: Ensure `.htaccess` is configured properly
2. **Files not loading**: Check file permissions and paths
3. **Mobile issues**: Verify responsive meta tags are present

### Support:
- Check your hosting provider's documentation
- Verify all files uploaded correctly
- Test in different browsers

Your website is now ready to go live with your custom domain!