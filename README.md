# 🎂 Launch Cake

Celebrate a go-live by cutting a cake together, digitally.

1. **Create the event**: name, date and time, host and description.
2. **Register the team**: add names and emails.
3. **Design the cake**: choose tiers, colours and a topper, then upload a logo or pictures and they're wrapped onto the cake. You can also generate a one-off 3D cake with **Meshy**.
4. **Pick the rewards**: each slice can carry a 💷 voucher or credit, a 🏅 badge (for the app, GitHub or Teams) and a 📝 review ticket. You can also give 🌟 shout-outs to teammates.
5. **Messages**: teammates leave messages before or during the launch. Each message is attached to the recipient's slice.
6. **Launch**: hit *Cut the cake*. The rocket lifts off, the cake splits into one slice per person, and everyone gets their slice.

## Repo layout

```
docs/SPEC.md          product spec: flows, roles, rewards, data model, architecture, roadmap
docs/MVP_PLAN.md      backend & pages plan: stack, routes, API, database, milestones
prototype/index.html  clickable single-page prototype (three.js); open it in a browser
```

## Run the prototype

Open `prototype/index.html` in a modern browser. It needs internet access because it loads three.js from jsDelivr. You can also serve the folder:

```bash
cd prototype && python3 -m http.server 8080   # then open http://localhost:8080
```

What works in the prototype:
- Event, team, cake designer, rewards, shout-outs and messages. Everything saves in the browser's localStorage.
- A procedural 3D cake (1–3 tiers) with your logo and photo on the top and sides. Its slices show real sponge and cream layers on the cut faces.
- **Load a Meshy `.glb`**: the model is sliced into one wedge per member using clipping planes.
- The launch animation: rocket lift-off, slices separating and confetti. You can then open each member's slice.
- Each slice shows its messages, shout-outs, a demo voucher code, a badge (SVG/PNG download and README markdown) and a review ticket form.

What's simulated:
- **Meshy generation**: no API key is wired in, so the prompt restyles the built-in cake. The real flow is in `docs/SPEC.md` §3.3.
- Voucher codes, emails and Teams delivery.

## Next steps
See the roadmap in [`docs/SPEC.md`](docs/SPEC.md#6-roadmap).
