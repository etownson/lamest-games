# Lamest Games

The name is a joke. The games aren't.

Home page for Lamest Games — free, open-source browser games built as a hobby with AI.
Live at **https://lamest.games/**

## Games
- [Ultra Ultralights](https://ultra-ultralights.lamest.games/) — ultralight racing, combat, and free flight
- [Neon Wars](https://neon-wars.lamest.games/) — Geometry Wars–inspired twin-stick shooter
- [VoxelVerse](https://voxelverse.lamest.games/) — first-person voxel survival with a story and co-op
- [Neon Wizard](https://neon-wizard.lamest.games/) — neon pinball with a built-in table editor
- [Muppetzilla](https://muppetzilla.lamest.games/) — two 80-foot puppets brawling in Midtown, with a physics lab

## Videos
- [Hyperbolic Holdings](https://youtu.be/mhf4RhrtxsY) — satirical animated explainer
- [Fire Together](https://youtu.be/xicAxmIlMpA) — a brief history of thinking machines (17-min animated documentary)

## Hosting
Each game lives in its own repo, served by GitHub Pages on a `lamest.games` subdomain:

| Game | URL | Repo |
|---|---|---|
| Ultra Ultralights | ultra-ultralights.lamest.games | [ultra-ultralights](https://github.com/etownson/ultra-ultralights) |
| Neon Wars | neon-wars.lamest.games | [neon-wars](https://github.com/etownson/neon-wars) |
| VoxelVerse | voxelverse.lamest.games | [voxelcraft-ds](https://github.com/etownson/voxelcraft-ds) |
| Neon Wizard | neon-wizard.lamest.games | [neon-pinball](https://github.com/etownson/neon-pinball) |
| Muppetzilla | muppetzilla.lamest.games | [muppetzilla](https://github.com/etownson/muppetzilla) |

To add a game:
1. In Cloudflare DNS, add a `CNAME` record from the subdomain to `etownson.github.io`, set to **DNS only** (grey cloud) so GitHub can issue the HTTPS certificate.
2. In the game repo, set the subdomain under Settings → Pages → Custom domain. This commits a `CNAME` file. Turn on **Enforce HTTPS** once the certificate is ready.
3. Add the game's card to `index.html` and its link to this README.

The old `etownson.github.io/<repo>/` URLs redirect to the subdomains.

Bugs and ideas: [Discussions](https://github.com/etownson/lamest-games/discussions)

Licensed under the MIT License.
