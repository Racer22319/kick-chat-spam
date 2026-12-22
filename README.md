# 🚀 RLS API Documentation

A REST API for managing follow and chat jobs, monitoring account balance, and tracking job statuses.

🌐 **Base URL:** `https://rlsapi.dpdns.org`

---

## 🔐 Authentication

All `/api/v1` endpoints require API key authentication.

You can authenticate using either of the following methods:

### 🔑 Option 1 — API Key Header
```http
x-api-key: YOUR_API_KEY
```

### 🛡️ Option 2 — Bearer Token
```http
Authorization: Bearer YOUR_API_KEY
```

Replace `YOUR_API_KEY` with your actual API key.

---

## 📡 Endpoints

### 💰 1. Get Balance
Retrieve your current account balance and live job count.

```http
GET /api/v1/balance
```

- 🔒 Authentication: Required

---

### 👥 2. Start Follow Job
Start a follow job for a specified username.

```http
POST /api/v1/follow
```

**📥 Request Body:**

```json
{
  "username": "axerynyt",
  "amount": 100,
  "wait": 0
}
```

| Parameter | Type | Required | Description |
|---|---|---|---|
| `username` | String | ✅ | Target username |
| `amount` | Integer | ✅ | Requested amount |
| `wait` | Number | ❌ | Optional wait setting |

---

### 💬 3. Start Chat Job
Start a chat job for a specified username.

```http
POST /api/v1/chat
```

**📥 Request Body:**

```json
{
  "username": "axerynyt",
  "amount": 100,
  "message": "Hello!",
  "wait": 0
}
```

| Parameter | Type | Required | Description |
|---|---|---|---|
| `username` | String | ✅ | Target username |
| `amount` | Integer | ✅ | Requested amount |
| `message` | String | ✅ | Chat message |
| `wait` | Number | ❌ | Optional wait setting |

---

### 🔎 4. Get Job Status
Retrieve the current status of a specific job.

```http
GET /api/v1/job/{job_id}
```

**📥 Path Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `job_id` | String | Unique job identifier |

---

### 📋 5. List Jobs
Retrieve a list of your submitted jobs.

```http
GET /api/v1/jobs
```

- 🔒 Authentication: Required

---

### 🛑 6. Stop Job
Stop one of your currently running jobs.

```http
POST /api/v1/job/{job_id}/stop
```

**📥 Path Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `job_id` | String | Unique job identifier |

---

### ❤️ 7. Health Check
Check whether the API is online.

```http
GET /health
```

- 🌍 Authentication: Not required

---

## ⚡ cURL Examples

### 👥 Start a Follow Job

```bash
curl -X POST https://rlsapi.dpdns.org/api/v1/follow \
  -H "x-api-key: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{
    "username": "axerynyt",
    "amount": 100
  }'
```

### 💬 Start a Chat Job

```bash
curl -X POST https://rlsapi.dpdns.org/api/v1/chat \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{
    "username": "axerynyt",
    "amount": 100,
    "message": "Hello!"
  }'
```

### 💰 Check Balance

```bash
curl https://rlsapi.dpdns.org/api/v1/balance \
  -H "x-api-key: YOUR_API_KEY"
```

### 📋 List Jobs

```bash
curl https://rlsapi.dpdns.org/api/v1/jobs \
  -H "x-api-key: YOUR_API_KEY"
```

### 🔎 Check Job Status

```bash
curl https://rlsapi.dpdns.org/api/v1/job/JOB_ID \
  -H "x-api-key: YOUR_API_KEY"
```

### 🛑 Stop a Job

```bash
curl -X POST https://rlsapi.dpdns.org/api/v1/job/JOB_ID/stop \
  -H "x-api-key: YOUR_API_KEY"
```

### ❤️ Health Check

```bash
curl https://rlsapi.dpdns.org/health
```

---

## 📊 Endpoint Overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/balance` | 💰 Balance and live count |
| `POST` | `/api/v1/follow` | 👥 Start follow job |
| `POST` | `/api/v1/chat` | 💬 Start chat job |
| `GET` | `/api/v1/job/{job_id}` | 🔎 Get job status |
| `GET` | `/api/v1/jobs` | 📋 List jobs |
| `POST` | `/api/v1/job/{job_id}/stop` | 🛑 Stop job |
| `GET` | `/health` | ❤️ Public health check |

---

## ⚠️ Important Notes

- 🔐 Keep your API key private.
- 🚫 Never expose API keys in public repositories or client-side applications.
- 📦 All request bodies must contain valid JSON.
- 🔑 Authenticated endpoints accept either `x-api-key` or Bearer token authentication.
- 🌍 The `/health` endpoint is publicly accessible.

---

<div align="center">

### 🚀 RLS API

**Simple. Fast. Powerful.**

🌐 `https://rlsapi.dpdns.org`

</div>
