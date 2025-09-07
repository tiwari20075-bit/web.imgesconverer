# Server Setup Instructions

## Complete Website Package

This package contains everything you need to host the ConvertPro website on your own server.

## What's Included

### Built Files (Ready to Upload)
- `dist/` folder - Complete website ready for production
- `index.html` - Main application file
- `assets/` - Optimized CSS and JavaScript files
- All images and icons embedded or optimized

### Source Files (For Customization)
- `src/` folder - React TypeScript source code
- `package.json` - Project dependencies
- Configuration files for building and development

## Hosting Options

### 1. Static File Hosting (Easiest)
**Best for**: Shared hosting, simple deployment

**Steps**:
1. Download/copy the entire `dist/` folder
2. Upload contents to your web server's public directory
3. Configure URL rewriting (see below)

**Supported Hosts**: Any web server (Apache, Nginx, IIS)

### 2. CDN/Static Hosting Services
**Best for**: Global performance, automatic SSL

**Options**:
- **Netlify**: Drag & drop the `dist/` folder
- **Vercel**: Connect GitHub repo or upload folder
- **AWS CloudFront + S3**: Upload to S3, configure CloudFront
- **Cloudflare Pages**: Connect repository or upload

### 3. VPS/Cloud Server
**Best for**: Full control, custom configurations

**Requirements**:
- Linux/Windows server
- Web server software (Apache/Nginx)
- Domain pointing to server IP

## Server Configuration

### Apache Configuration
Create `.htaccess` in your public folder:
```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteRule ^index\.html$ - [L]
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule . /index.html [L]
</IfModule>

# Enable compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>

# Set cache headers
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
</IfModule>
```

### Nginx Configuration
Add to your server block:
```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    root /var/www/html;
    index index.html;

    # Handle client-side routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Enable gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;
}
```

## Domain Setup

### DNS Configuration
Point your domain to your server:
1. **A Record**: `yourdomain.com` → `your-server-ip`
2. **CNAME Record**: `www.yourdomain.com` → `yourdomain.com`

### SSL Certificate (HTTPS)
**Free Options**:
- Let's Encrypt (most VPS providers support this)
- Cloudflare SSL (if using Cloudflare)
- Hosting provider SSL (many include free certificates)

## File Upload Methods

### FTP/SFTP
```bash
# Using command line
scp -r dist/* user@yourserver.com:/var/www/html/

# Or use FTP clients like FileZilla
```

### cPanel File Manager
1. Login to cPanel
2. Open File Manager
3. Navigate to `public_html/`
4. Upload and extract files

### Git Deployment (Advanced)
```bash
# On your server
git clone your-repository
cd your-repository
npm install
npm run build
# Copy dist/ contents to web root
```

## Testing Your Deployment

### Checklist:
- [ ] Website loads at your domain
- [ ] All converter cards display properly
- [ ] Responsive design works on mobile
- [ ] Images and icons load correctly
- [ ] Login modal functions properly
- [ ] No console errors in browser

### Performance Testing:
- Use Google PageSpeed Insights
- Test loading speed from different locations
- Verify mobile responsiveness

## Maintenance

### Updates:
1. Modify source files in `src/`
2. Run `npm run build`
3. Upload new `dist/` contents to server

### Monitoring:
- Set up uptime monitoring
- Monitor server resources
- Check for broken links regularly

## Security Considerations

- Keep server software updated
- Use HTTPS (SSL certificate)
- Regular backups
- Monitor access logs
- Consider using a Web Application Firewall (WAF)

Your website is now ready for production hosting!