# Next.js Production Deployment with Nginx

A practical Linux infrastructure project demonstrating how to
deploy a Next.js production application on Ubuntu using Nginx
as a reverse proxy.

## Project Overview

This project demonstrates the deployment of a production-built
Next.js application behind an Nginx web server.

Nginx receives incoming HTTP requests on port 80 and forwards
them to the Next.js application running on port 3000.

## Architecture

Windows Browser
      |
      v
Nginx :80
(Ubuntu WSL)
      |
      v
Next.js :3000
      |
      v
ALIEN DEV WORKS Portfolio

## Technologies Used

- Ubuntu Linux
- Nginx
- Node.js
- npm
- Next.js
- Bash
- cURL

## Implementation

### 1. Production Build

Built the Next.js application:

    npm run build

### 2. Start the Application

Started the production server:

    npm start -- --hostname 127.0.0.1 --port 3000

### 3. Nginx Configuration

Configured Nginx to listen on port 80 and forward requests
to the Next.js application.

Configuration file:

    nginx/alien-dev-works.conf

### 4. Configuration Validation

Validated the Nginx configuration:

    sudo nginx -t

### 5. Reload Nginx

Applied the configuration:

    sudo systemctl reload nginx

### 6. Deployment Verification

Tested the application using cURL:

    curl -I http://localhost
    curl -I http://localhost/projects

Both endpoints returned HTTP 200 OK.

## Skills Demonstrated

- Linux system administration
- Nginx installation and configuration
- Reverse proxy configuration
- Node.js application deployment
- Linux service management
- HTTP troubleshooting
- Network connectivity testing
- Configuration backup and validation

## Important Notes

This is a local deployment running inside Ubuntu WSL.

The Next.js application must be running for Nginx to
successfully forward requests.

The original application and its environment variables
are maintained separately and are not included in this
repository.

## Author

ALIEN DEV WORKS
