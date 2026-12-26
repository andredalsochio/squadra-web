# ![](docs/squadra.svg) Squadra Web

Squadra helps people who organize regular games take a group from a player list to a tournament final. Build teams, enter scores and see the winners advance automatically in a four-team bracket.

This repository contains the web interface. In the Portuguese UI, a *patota* is a group of friends who play together.

**React 19 · TypeScript · Vite · Material UI · Tailwind CSS**

[Backend API](https://github.com/andredalsochio/squadra-api) · [Routes](src/routes.tsx) · [Group details](src/pages/PatotaDetails/PatotaDetails.tsx)

## Try the main workflow

1. Open **Patotas Ativas** to find a group or create one. Set its owner, date, player limit and monthly fee.
2. Open **Resumo** to review the group details. Switch to **Elenco** to manage players.
3. Use **Eventos & Times** to organize teams and follow tournament matches.

## From a roster to a final

```mermaid
flowchart LR
  A[Group] --> B[Roster]
  B --> C[Team selection]
  C --> D[Tournament]
  D --> E[Semifinal scores]
  E --> F[Final]
```

For a four-team tournament, enter a score and mark each semifinal as finished. The [API](https://github.com/andredalsochio/squadra-api#tournament-formats) advances each winner into the final. The [calendar](src/components/PatotaCalendar.tsx) lets you revisit past tournaments.

## Run locally

Use Node.js 22.13+ and npm. Start the [Squadra API](https://github.com/andredalsochio/squadra-api#getting-started) first. The web app uses `http://localhost:3000` by default. To change it, set `VITE_API_URL` in `.env.local` at the repository root.

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. The interface is in Portuguese.

**Local demo:** The public API implements group management but has no `POST /login` endpoint. For local development, the sign-in screen provides **Entrar modo Desenvolvedor**. Use this only with a local test database. Regular sign-in requires a compatible authentication service.

## How the app fits together

| Layer | Responsibility |
| --- | --- |
| [Routes](src/routes.tsx) | Separate guest and signed-in screens with React Router. |
| [Pages](src/pages) | Handle group creation, editing, roster management and tournaments. |
| [Components](src/components) | Share UI elements between screens. |
| [DTOs](src/dto) and [helpers](src/helpers) | Describe API data and handle common tasks such as request headers. |

## Verification

```bash
npm run lint
npm run build
npm run preview
```

The production build and lint run separately. The current lint checks flag an unused expression in PatotaCalendar and two explicit any types in PatotaDetails. The project has no automated test script yet. For a manual check, create a group, add a player, reload the details page and confirm that the player appears in the roster.

## Next steps

- Add an end-to-end test for the group and roster workflow.
- Align the sign-in contract with the public API.
