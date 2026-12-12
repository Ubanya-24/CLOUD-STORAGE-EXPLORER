Cloud Storage Explorer

By Ubanya A · GitHub: Ubanya-24 · ubanyaanbarasu@gmail.com

A web-based file explorer for Amazon S3 and S3-compatible storage (such as MinIO), built with Node.js, Express and the AWS SDK for JavaScript v3. Browse buckets and folders, upload files, preview, download, rename and delete objects from the browser.

1. Project structure
text
cloud-storage-explorer/
├── server.js            # Express API + AWS S3 SDK calls
├── package.json
├── .env.example         # copy to .env and fill in
├── docker-compose.yml   # local MinIO (free S3-compatible storage)
└── public/
    ├── index.html
    ├── styles.css
    └── script.js        # frontend (calls the /api routes)
2. Features
List, create and delete buckets
Folder navigation with breadcrumbs (S3 prefixes and delimiters)
Upload multiple files (button or drag and drop, up to 50 MB each)
Preview images and text files, download through short-lived presigned URLs
Rename and delete files and folders (folder operations act on every object inside)
Filter files in the current folder
Optional HTTP Basic authentication
3. Screenshots
<!-- After you take screenshots, save them in a screenshots/ folder, then remove the comment markers around the lines below. --> <!-- ![Bucket and file list](screenshots/file-list.png) ![Image preview](screenshots/preview.png) -->
4. Run locally with MinIO (no AWS account needed)

Requirements: Node.js 18+ and Docker.

bash
git clone https://github.com/Ubanya-24/cloud-storage-explorer.git
cd cloud-storage-explorer
docker compose up -d          # starts MinIO on :9000 (console on :9001)
cp .env.example .env          # default values already match MinIO
npm install
npm start

Open http://localhost:3000. MinIO console: http://localhost:9001 (user minioadmin, password minioadmin).

If a browser download or preview does not work, make sure S3_ENDPOINT uses a host the browser can reach (presigned URLs point to it).

5. Run against real AWS S3
In IAM, create a user (or role) with a limited policy, replacing the account-specific parts as needed:
json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:ListAllMyBuckets", "s3:CreateBucket", "s3:DeleteBucket",
               "s3:ListBucket", "s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
    "Resource": "*"
  }]
}
Create an access key for that user.
In .env, remove S3_ENDPOINT and set AWS_REGION, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY.
npm install && npm start.

Narrow Resource to specific bucket ARNs once you know which buckets you need. Set an AWS Budget alert before experimenting, and delete test buckets afterwards. Check current S3 pricing and Free Tier terms.

6. API reference
Method	Route	Purpose
GET	/api/buckets	List buckets
POST	/api/buckets	Create bucket {name}
DELETE	/api/buckets/:bucket	Delete an empty bucket
GET	/api/objects?bucket=&prefix=	List folders and files under a prefix
POST	/api/folders	Create folder {bucket, prefix, name}
POST	/api/upload	Multipart upload (bucket, prefix, files)
GET	/api/url?bucket=&key=&download=1	Presigned GET URL (5 minutes)
DELETE	/api/objects	Delete file or folder {bucket, key}
POST	/api/rename	Rename or move {bucket, from, to} (copy then delete)
7. Security notes
Never commit .env. It is already in .gitignore.
The app has full access to whatever the configured credentials allow. Set APP_USER and APP_PASS if it is reachable by anyone else, and put it behind HTTPS (for example a reverse proxy) before exposing it to the internet.
Inputs (bucket names, keys, prefixes) are validated server-side and .. path segments are rejected.
Uploads are held in memory (50 MB limit per file). For larger files, switch to multipart or presigned PUT uploads.
8. Ideas to extend
User login (JWT or Cognito) with per-user prefixes
Presigned PUT uploads straight from the browser, with progress bars
Bucket versioning and lifecycle rules in the UI
Deploy on AWS EC2 or ECS, or containerise with a Dockerfile
9. Project summary

Objective: Build a browser-based explorer for cloud object storage.

Backend: Node.js, Express, AWS SDK v3 (@aws-sdk/client-s3, s3-request-presigner), Multer.

Frontend: HTML, CSS, vanilla JavaScript.

Cloud service: Amazon S3 (or MinIO locally).

10. Author

Ubanya A

GitHub: Ubanya-24
Email: ubanyaanbarasu@gmail.com
LinkedIn: Ubanya Anbarasu

Licensed under the MIT License (see LICENSE).
