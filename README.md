# Cloud Resume Website

This project is a static website hosted on AWS S3 + CloudFront with a backend visitor counter built using API Gateway, Lambda, and DynamoDB.

## Features
- Frontend: Static HTML page
- Backend: AWS Lambda (Python) for visitor counter
- Database: DynamoDB for storing counts

## How to Run Locally
Frontend:
```bash
open src/frontend/index.html


python src/backend/app.py

cat > src/frontend/index.html <<'EOF'
<!doctype html>
<html>
  <head>
    <title>Satya | Cloud Resume</title>
  </head>
  <body>
    <h1>Cloud Resume</h1>
    <p>Visitor count: <span id="count">...</span></p>
  </body>
</html>
