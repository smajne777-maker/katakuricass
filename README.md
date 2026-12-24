# Katakuri goat

Node.js landing page with a button to https://t.me/katakurigod.

## Bothost setup

- Runtime: Node.js 18 or newer
- Main file: `server.js`
- Start command: `npm start`
- The server binds to `0.0.0.0` and uses the `PORT` value supplied by Bothost.
- `bothost.json` marks the project as Node.js and sets `server.js` as its entry point.

Upload `katakuri-goat-node.zip` in Bothost's archive deployment flow. Select Node.js and enter `server.js` as the main file if asked. After deploy, enable the web domain in the panel. The page itself does not use a Telegram bot token, but Bothost's bot deployment flow asks for one.