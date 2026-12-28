# Yet another Scrum Poker app

![Vue.js](https://img.shields.io/badge/vuejs-%2335495e.svg?style=for-the-badge&logo=vuedotjs&logoColor=%234FC08D)
![Nuxt JS](https://img.shields.io/badge/Nuxt-002E3B?style=for-the-badge&logo=nuxt&logoColor=#00DC82)
![UnoCSS](https://img.shields.io/badge/unocss-333333.svg?style=for-the-badge&logo=unocss&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)

I was fed up with some ad-bloated and freemium limited Scrum Poker apps, so I used bolt.new to make one for our team.

## Features
- 👥 Hosting multiple individual rooms at the same time (websockets!)
- 🔗 Join rooms via shared link - you don't have to mess with room codes (mostly)
- 📐 Card and table layout for votes (requested feature)
- 🪙 Effortless hosting - the current version uses Github Pages & a self-hosted NodeJS instance for websockets service
- 🎉 Emoji reactions for no reason, also "tada" 🎉 emojis shown when all the estimates align (fun!) 
- 👞 Hidden kick function (activate it by typing the code `roundhousekick`) - not like unwanted peeps could join your session without room code, but this allows to kick AFK or lazy peeps

## WIP changes
- [ ] Migrate fully to on-prem
- [ ] Prepare docker-compose.yml to host the app on prod nicely - meaning it needs build, then running a web server and the websocket

## (Un)planned improvements / Nice to haves
- [ ] Add custom emoji reactions / improve existing reaction style & positioning
- [ ] Add "nudge" option to bother procrastinating estimators
- [ ] Use translations?
- [ ] Load Google Fonts locally
- [ ] Reduce layout shifts



