# BSL Meet: OAuth 2.0 Login and WebRTC Video Calling

A multi-user video call and chat app written in the **Bonezegei Scripting Language (BSL) v1.3.4**.
Users sign in with **Google** or **GitHub** (OAuth 2.0), then join a peer-to-peer **WebRTC** room of up to 8 participants with live chat.

Laboratory activity: *OAuth 2.0 Authentication & WebRTC Video Calling with BSL* (MSU-IIT).
Starter code: [msuiit-ph/BSL_OAuth_and_WebRTC](https://github.com/msuiit-ph/BSL_OAuth_and_WebRTC).

- **Deployment:** GitHub Codespaces (HTTPS provided by the Codespaces port-forwarding proxy)

---

## Features

- Google and GitHub OAuth 2.0 sign-in, with server-side sessions in an `HttpOnly; Secure; SameSite=Lax` cookie.
- WebSocket signaling (`/signal`) that only accepts connections with a valid session.
- WebRTC mesh calls for up to 8 participants, with camera and microphone toggles.
- STUN and optional TURN relay, so participants on different networks can connect.
- Real-time group chat, with avatars and message bubbles.
- Responsive redesign: split-screen login, adaptive video grid, floating control dock, and a chat drawer on mobile.

The server only handles login, signaling, and chat. Audio and video go directly between browsers, or through a TURN relay when a direct path isn't possible.

---

## Project Structure

```
.
├── app.bzg              # HTTPS/WSS server: OAuth, sessions, signaling, chat
├── config.example.bzg   # Safe template; copy to config.bzg (git-ignored)
├── package.json         # BSL dependency (http)
├── public/
│   ├── index.html       # Login view + video/chat view + WebRTC client script
│   └── styles.css       # Full UI styling
├── cert/                # Local TLS certificates (git-ignored)
└── .gitignore
```

---

## Setup and Installation

### Install BSL v1.3.4

**Windows:** uninstall any older version, then install or update *Bonezegei Scripting Language* from the Microsoft Store.

**Linux / Codespaces:**

```bash
wget https://github.com/bonezegei/Bonezegei_Scripting_Language/raw/refs/heads/main/Release/Latest/Bonezegei-x86.deb
sudo apt update && sudo apt install -y ./Bonezegei-x86.deb
bonezegei --version     # must show v1.3.4
```

### 2 Clone and install dependencies

```bash
git clone https://github.com/utthee/BSL_OAuth_and_WebRTC.git
cd BSL_OAuth_and_WebRTC
bzg install
```

### 3 Create OAuth credentials

**Google** (Cloud Console, *APIs & Services*):
1. Configure the **OAuth consent screen** as an External app and add every group member as a **Test user**.
2. *Credentials > Create Credentials > OAuth client ID > Web application*.
3. Add the authorized redirect URI `<baseUrl>/google-callback`.

**GitHub** (*Settings > Developer settings > OAuth Apps > New OAuth App*):
1. Homepage URL: `<baseUrl>`
2. Authorization callback URL: `<baseUrl>/github-callback`
3. Generate a client secret.

### Configure `config.bzg`

`config.bzg` holds secrets and is **git-ignored**. Create it from the template:

```bash
cp config.example.bzg config.bzg
```

Then fill in your values. There are two supported modes:

| Setting | Codespaces / hosted (HTTPS by proxy) | Local (`https://localhost`) |
|---|---|---|
| `baseUrl` | `https://<codespace>-8080.app.github.dev` | `https://localhost` |
| `googleRedirectUri` | `<baseUrl>/google-callback` | `https://localhost/google-callback` |
| `githubRedirectUri` | `<baseUrl>/github-callback` | `https://localhost/github-callback` |
| `serverPort` | `8080` | `443` |
| `useTLS` | `0` | `1` |
| `altOrigin` | `"http://localhost:8080"` | `""` |

`baseUrl` must have no trailing slash. The server compares it with the browser's `Origin` header.

### Local only: generate a self-signed certificate

```bash
mkdir -p cert
openssl req -x509 -newkey rsa:4096 -keyout cert/key.pem -out cert/cert.pem -sha256 -days 365 -nodes -subj "/CN=localhost"
```

In Git Bash on Windows, prefix the command with `MSYS_NO_PATHCONV=1` so `/CN=localhost` isn't rewritten into a Windows path.
Codespaces needs no certificate, because the proxy terminates TLS.

### Run

```bash
bzg run
```

The terminal prints `Open <baseUrl>`. In Codespaces, set port **8080** to **Public** (*Ports* tab > right-click > *Port Visibility > Public*) so teammates can reach it.

### Optional: TURN relay for different networks

STUN is enough for many networks. When participants are behind strict NATs or firewalls, add a TURN server (for example a Metered free credential) to `config.bzg`:

```
var turnUrls = ["turn:<host>:80", "turn:<host>:443", "turns:<host>:443?transport=tcp"];
var turnUsername = "<username>";
var turnCredential = "<credential>";
```

Open the app with `?relay=1` (for example `<baseUrl>/?relay=1`) to force TURN-only and confirm the relay works.

---

## Security Configuration

- `.gitignore` excludes `config.bzg`, `cert/`, `*.pem`, and `*.key`.
- `config.example.bzg` is the committed template, with placeholder values only.
- TURN credentials live in `config.bzg` and reach the browser only through `/api/ice`, which requires a valid login session. They are never written into `public/index.html`.

> Note: the commit `Add configuration variables for OAuth clients` comes from the starter repository and contains placeholder values only.

---

## License

MIT. See [LICENSE](LICENSE).