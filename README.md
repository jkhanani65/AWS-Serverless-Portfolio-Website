# Jawwad Khanani - Animated Portfolio Website with Live Visit Counter

![AWS S3](https://img.shields.io/badge/AWS-S3-orange)
![Lambda](https://img.shields.io/badge/AWS-Lambda-yellow)
![DynamoDB](https://img.shields.io/badge/AWS-DynamoDB-blue)
![API Gateway](https://img.shields.io/badge/API-Gateway-purple)
![Python](https://img.shields.io/badge/Python-3.12-green)

A fully animated and responsive static portfolio website hosted on **Amazon S3**, with a **live visit counter** stored in **Amazon DynamoDB** using a **Python Lambda function** connected through **Amazon API Gateway REST API**.

## About Me

**Jawwad Khanani** - BCA Graduate (2018)

- **Email:** khanani65@gmail.com
- **GitHub:** https://github.com/jkhanani65
- **Repositories:** https://github.com/jkhanani65?tab=repositories

### Skills
- **Linux Administration:** File permissions, process management, system logs, command line
- **Networking:** DNS, TCP/IP, ports, SSH, firewalls
- **AWS:** EC2, VPC, S3, IAM, CloudWatch
- **DevOps Practice:** Automation, CI/CD mindset, monitoring, Git & GitHub

## Features

- Fully animated hero section with typing effect
- Particle network background and cursor glow
- Animated photo frame with 3D tilt on mouse move
- Scroll reveal animations for all sections
- Skills, Education timeline, and Projects sections
- Live visit counter in hero section and footer
- Visit counted only once per browser session
- Fully responsive for mobile, tablet, and desktop
- Photo fallback `JK` if image is missing

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | HTML, CSS, JavaScript, Font Awesome, Google Fonts |
| Hosting | Amazon S3 Static Website Hosting |
| Database | Amazon DynamoDB |
| Backend | AWS Lambda - Python 3.12 |
| API | Amazon API Gateway - REST API |
| Security | IAM Role Policy for DynamoDB |

## Architecture

```mermaid
graph TD
    A[Visitor Browser] -->|1. GET Website| B[Amazon S3<br/>Static Website Hosting]
    B -->|2. POST /visits - First Visit<br/>GET /visits - Returning Visit| C[Amazon API Gateway<br/>REST API - /visits]
    C -->|3. Lambda Proxy Integration| D[AWS Lambda<br/>Python - jawwad-visits]
    D -->|4. GetItem / UpdateItem ADD count 1| E[Amazon DynamoDB<br/>jawwad-portfolio-visits]
    E --> D
    D --> C
    C --> B
    B --> A
```

**How the counter works:**
1. Visitor opens the website from S3.
2. JavaScript checks `sessionStorage`.
3. If first visit in this session, it sends `POST /visits` to increment the count.
4. If returning visit, it sends `GET /visits` to only read the count.
5. Lambda updates DynamoDB atomically and returns `{"count": N}`.
6. Frontend displays the count with an animated count-up effect.

## Folder Structure

```
jawwad-portfolio/
├── README.md              <- This file
├── template.yaml          <- Optional SAM template
├── lambda/
│   └── lambda_function.py <- Python Lambda code
└── site/                  <- ONLY this folder is uploaded to S3
    ├── index.html
    ├── css/
    │   └── style.css
    ├── js/
    │   ├── config.js      <- API URL is entered here
    │   └── main.js
    └── assets/
        └── jawwad.jpg     <- Profile photo
```

> **Important:** Do NOT upload `README.md`, `template.yaml`, or `lambda/` folder to S3. Only upload the contents of the `site/` folder.

## Prerequisites

- AWS Account with IAM access
- AWS CLI and SAM CLI (only if using SAM deployment)
- A browser (Chrome / Edge)

Use the same AWS Region for all services, e.g. **US East (N. Virginia) us-east-1**.

## Setup - Graphical Method (AWS Console)

### Step 1: Create S3 Bucket for Static Website

1. Go to **S3 Console -> Create bucket**
2. Bucket name: `jawwad-portfolio-2025-yourname` (must be globally unique, lowercase)
3. Region: `us-east-1`
4. Go to **Properties -> Static website hosting -> Enable**
   - Index document: `index.html`
5. Go to **Permissions -> Block Public Access -> Edit**
   - Uncheck **Block all public access** -> Save changes
6. Go to **Permissions -> Bucket policy -> Edit** and add:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::jawwad-portfolio-2025-yourname/*"
    }
  ]
}
```

7. Upload the **contents** of `site/` folder (not the `site` folder itself) to the bucket root.
8. Your website URL will be:
   `http://jawwad-portfolio-2025-yourname.s3-website-us-east-1.amazonaws.com`
   > Use `http://`, not `https://`. S3 website endpoints do not support HTTPS.

### Step 2: Create DynamoDB Table

1. Go to **DynamoDB -> Create table**
2. Table name: `jawwad-portfolio-visits`
3. Partition key: `pk` (Type: String)
4. Table settings: **Default settings** (On-demand)
5. Click **Create table** and wait for status **Active**

No need to create the item manually. Lambda creates it on the first POST visit as:
```json
{
  "pk": "site#visits",
  "count": 0
}
```

### Step 3: Create Lambda Function (Python)

1. Go to **Lambda -> Create function -> Author from scratch**
2. Function name: `jawwad-visits`
3. Runtime: **Python 3.12**
4. Architecture: **x86_64**
5. Paste the code from `lambda/lambda_function.py` (see below)
6. **Runtime settings -> Handler:** `lambda_function.lambda_handler`
7. **Configuration -> Environment variables:**
   - Key: `TABLE_NAME`
   - Value: `jawwad-portfolio-visits`
8. **Configuration -> General configuration:**
   - Memory: `128 MB`
   - Timeout: `5 sec`
9. **Configuration -> Permissions -> Role name -> Create inline policy**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:UpdateItem"],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/jawwad-portfolio-visits"
    }
  ]
}
```
Replace `123456789012` with your Account ID and `us-east-1` with your region. Name the policy `DynamoVisitsAccess`.

10. Click **Deploy**

**Lambda Code (`lambda_function.py`):**

```python
import json
import logging
import os
from decimal import Decimal

import boto3
from botocore.exceptions import ClientError

logger = logging.getLogger()
logger.setLevel(logging.INFO)

TABLE_NAME = os.environ.get("TABLE_NAME")
COUNTER_KEY = {"pk": "site#visits"}
table = boto3.resource("dynamodb").Table(TABLE_NAME)

HEADERS = {
    "Content-Type": "application/json",
    "Cache-Control": "no-store",
    "Access-Control-Allow-Origin": "*",
    "Access-Control-Allow-Methods": "GET,POST,OPTIONS",
    "Access-Control-Allow-Headers": "content-type",
}

def respond(status_code, body):
    return {"statusCode": status_code, "headers": HEADERS, "body": json.dumps(body)}

def to_int(v):
    return 0 if v is None else int(v) if isinstance(v, Decimal) else int(v)

def lambda_handler(event, context):
    method = event.get("httpMethod", "GET").upper()
    if method == "OPTIONS":
        return respond(200, {"message": "preflight ok"})
    try:
        if method == "POST":
            r = table.update_item(Key=COUNTER_KEY, UpdateExpression="ADD #c :one",
                ExpressionAttributeNames={"#c": "count"},
                ExpressionAttributeValues={":one": 1}, ReturnValues="UPDATED_NEW")
            return respond(200, {"count": to_int(r["Attributes"]["count"])})
        if method == "GET":
            r = table.get_item(Key=COUNTER_KEY)
            return respond(200, {"count": to_int(r.get("Item", {}).get("count", 0))})
        return respond(405, {"error": "Method not allowed"})
    except ClientError as err:
        logger.error("DynamoDB error: %s", err)
        return respond(500, {"error": "dynamodb_error", "detail": err.response["Error"]["Code"]})
    except Exception as err:
        logger.exception("Unexpected error")
        return respond(500, {"error": "internal_error", "detail": str(err)})
```

### Step 4: Create REST API in API Gateway

1. Go to **API Gateway -> Create API -> REST API** (not HTTP API)
2. API name: `jawwad-portfolio-rest-api`
3. **Resources -> Select `/` -> Create resource**
   - Resource name: `visits`
   - Resource path becomes: `/visits`
   - Enable CORS
4. Create method **GET** on `/visits`:
   - Integration type: **Lambda function**
   - **Use Lambda proxy integration: ON**
   - Lambda function: `jawwad-visits`
5. Create method **POST** on `/visits` with the same Lambda proxy integration.
6. **Actions -> Enable CORS:**
   - Access-Control-Allow-Origin: `*`
   - Access-Control-Allow-Methods: `GET,POST,OPTIONS`
   - Access-Control-Allow-Headers: `content-type`
7. **Deploy API -> New stage:** `prod`
8. Copy the **Invoke URL** from **Stages -> prod** and add `/visits` at the end:
   `https://8pgoghtbn1.execute-api.us-east-1.amazonaws.com/prod/visits`

### Step 5: Connect Frontend to API

Open `site/js/config.js` and replace the placeholder with your Invoke URL:

```javascript
window.PORTFOLIO_CONFIG = {
  API_URL: "https://8pgoghtbn1.execute-api.us-east-1.amazonaws.com/prod/visits",
};
```

Upload the updated `config.js` to the `js/` folder in S3, replacing the old file.

### Step 6: Test

- [ ] Lambda Test with `{"httpMethod": "GET"}` returns `{"count": N}`
- [ ] Lambda Test with `{"httpMethod": "POST"}` increments count by 1
- [ ] Open Invoke URL in browser returns `{"count": N}`
- [ ] Open website in Incognito window - visit count shows a number
- [ ] Check DynamoDB -> Explore table items -> `site#visits` count matches website

## Troubleshooting

| # | Problem | Cause | Solution |
| :--- | :--- | :--- | :--- |
| 1 | Website showing unstyled HTML only | Only `index.html` copied, `css/` and `js/` folders missing | Create full structure `site/css`, `site/js`, `site/assets` and upload all files |
| 2 | PowerShell: `create-portfolio.ps1` does not exist | Running from `C:\Windows\system32`, file saved as `.ps1.txt` | `cd` to Desktop, Save As All Files, Save as UTF-8 with BOM |
| 3 | Photo not showing, `JK` placeholder visible | `assets/jawwad.jpg` missing or wrong extension like `.jpg.png` | Save photo as `jawwad.jpg` in `site/assets`, enable file extensions, press Ctrl+F5 |
| 4 | S3 website 403 Forbidden | Block Public Access ON, no bucket policy, using https, nested `site/` folder | Turn OFF Block Public Access, add `s3:GetObject` bucket policy, use `http://...s3-website...`, upload contents not folder |
| 5 | Lambda test failed, API Internal Server Error | Node.js runtime with Python code, wrong filename, wrong handler, `TABLE_NAME` missing | Create Python 3.12 function, file `lambda_function.py`, handler `lambda_function.lambda_handler`, env var `TABLE_NAME=jawwad-portfolio-visits` |
| 6 | AccessDenied / ResourceNotFound from DynamoDB | Missing IAM policy, wrong table name or region | Add inline policy `DynamoVisitsAccess`, use same region for all services |
| 7 | API working but website not showing visits | `config.js` in S3 still has placeholder, browser cache | Update `config.js` with real Invoke URL, re-upload to S3, press Ctrl+F5, test in Incognito |
| 8 | Console: 403 Missing Authentication Token | POST method missing on `/visits`, API not redeployed, CORS not enabled | Create GET, POST, OPTIONS methods with Lambda proxy, Enable CORS `*`, Deploy API to `prod` |
| 9 | Garbled character `â€"` instead of dash | PowerShell 5.1 saved file UTF-8 without BOM | Re-save as UTF-8 with BOM or replace with `\u2014` / hyphen |
| 10 | `favicon.ico` 404 error | No favicon file in project | Harmless error, can be ignored or add a `favicon.ico` |

## Future Enhancements

- Add CloudFront for HTTPS and faster delivery
- Add custom domain via Route 53 and ACM certificate
- Add favicon and SEO meta tags
- Add contact form using Lambda + SES

## Contact

- **Email:** khanani65@gmail.com
- **GitHub:** https://github.com/jkhanani65

---

Built with HTML, CSS, JavaScript, AWS S3, Lambda, API Gateway, and DynamoDB.