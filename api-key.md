# 🔑 How to Get Your RLS API Key

Want to use the RLS API? You'll first need to join our Discord server to request an API key.

## 💬 Step 1 — Join Our Discord

Join the official RLS Discord server to get started.

**[🎮 Join the RLS Discord Server](https://discord.gg/rlsbotting)** **if that link doesnt work use this [one](https://discord.gg/GCapD22h4r)**

## 🎟️ Step 2 — Request an API Key

Once you've joined:

1. 📥 Head over to the designated CMDS channel.
2. 🎫 run /setup and follow the instructions .

## 🔐 Step 3 — Configure Your API Key

Once you've received your key, include it in your API requests using either authentication method.

**Option 1 — API Key Header**
```http
x-api-key: YOUR_API_KEY
```

**Option 2 — Bearer Token**
```http
Authorization: Bearer YOUR_API_KEY
```

## 🚀 Step 4 — Start Using the API

You're ready to start making requests!

Example:

```bash
curl https://rlsapi.dpdns.org/api/v1/balance \
  -H "x-api-key: YOUR_API_KEY"
```

## ⚠️ Important

- 🔒 Never share your API key publicly.
- 🚫 Do not upload your API key to GitHub.
- 📩 Contact the Discord staff if you experience API access issues.
- 🔑 Each user should use their own API key.

---

<div align="center">

### 🚀 RLS API Access

**Join. Request. Integrate.**

💬 Join our Discord to get started!

</div>
