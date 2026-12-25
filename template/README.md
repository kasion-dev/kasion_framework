# __APP_TITLE__

https://__DOMAIN__ — built with kasion_framework.

```bash
export PATH="$HOME/.nvm/versions/node/v22.23.1/bin:$PATH"
npm install             # first time only: installs wrangler for this app
npm run migrate:local   # create the local tables
npm run dev             # http://localhost:8787/?as=alice
npm run check
npm run deploy
```
See `CLAUDE.md` for the project layout and conventions.
