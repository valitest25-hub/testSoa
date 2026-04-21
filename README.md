# Basic Nginx + Docker Setup

## Files Structure
```
.
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
└── html/
    └── index.html
```

## Quick Start

1. **Copy all files to your server** in the same directory structure

2. **Start the container:**
   ```bash
   docker-compose up -d
   ```

3. **Access your server:**
   - Open browser: `http://your-server-ip:8080`

4. **Stop the container:**
   ```bash
   docker-compose down
   ```

5. **View logs:**
   ```bash
   docker-compose logs -f
   ```

## Customize

- **Change port**: Edit `docker-compose.yml`, modify `"8080:80"` to `"YOUR_PORT:80"`
- **Add your content**: Replace `html/index.html` with your own files
- **Nginx config**: Edit `nginx/nginx.conf` for advanced settings

## Notes
- Requires Docker and Docker Compose installed
- Default port is 8080 (change in docker-compose.yml if needed)
