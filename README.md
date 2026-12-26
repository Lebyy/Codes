<h1 align="center">Codes</h1>
<p align="center">
  <img src="assets/banner.svg" alt="Codes banner: small Discord.js examples and snippets" width="100%">
</p>
<p align="center">
  <a href="https://github.com/Lebyy/Codes/blob/master/chatbot/package.json"><img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"></a>
  <a href="https://github.com/discordjs/discord.js"><img alt="discord.js 12" src="https://img.shields.io/badge/discord.js-12-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
  <a href="https://nodejs.org"><img alt="Node.js 12" src="https://img.shields.io/badge/Node.js-12-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"></a>
</p>

Small Discord.js examples and code snippets. Each sample has its own `package.json`.

## 🧭 Sample flows

<p align="center">
  <img src="assets/flow.svg" alt="Two sample flows: a Discord message goes through the chatbot handler to its remote API, or through the rank card handler to quick.db and canvacord." width="100%">
</p>

## 🤖 Chatbot

`chatbot/index.js` replies to messages in a channel named `chatbot`. It uses `discord.js` 12 and `node-fetch` to call the AffiliatePlus chatbot endpoint.

```sh
cd chatbot
npm install
# set TOKEN in index.js
npm start
```

## 🏆 Rank card tutorial

`rankcardtutorial/bot.js` tracks XP with `quick.db` and draws a rank card or leaderboard with `canvacord`. It has `rank` and `leaderboard` commands.

```sh
cd rankcardtutorial
npm install
# set TOKEN on the last line of bot.js
# set the command prefix in config.json
npm start
```

## 🔗 Links

- [GitHub repository](https://github.com/Lebyy/Codes)
- [discord.js](https://discord.js.org)

## 🙌 Credit

Credit Lebyy when reusing these samples. Licenses are declared per sample in `package.json`.
