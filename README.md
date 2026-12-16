# Dollar access radar (prototype)

A one-page prototype: which fintechs and banks outside the US to contact this week about dollar access.
Static HTML, no build step, no backend. The pipeline is saved in the browser (localStorage).

## Deploy on Render
1. Put `index.html`, `render.yaml` and this README in a new GitHub repository.
2. On Render: New > Blueprint, pick the repository (it reads `render.yaml`).
   Or: New > Static Site, Build command empty, Publish directory `.`.
3. Render gives you a URL like `https://dollar-access-radar.onrender.com`.
