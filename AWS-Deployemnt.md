# Architecture
1. EC2 (VM): Postgres database instance.
2. EC2 (VM): Kotlin backend instance running in Docker.
3. Amazon S3: For file storage (e.g., images, media, logs) that your application can read/write to.
4. AWS Amplify/S3 + CloudFront: React frontend hosting.