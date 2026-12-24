<div align="center">

<img src="frontend/public/android-chrome-512x512.png" width="96" alt="HorariU logo" />

# HorariU

**Every conflict-free class schedule, from the courses you pick**

[**Open the app**](https://horariu.com) · [**Report a bug**](https://github.com/UCR-Projects/Horariu/issues) · [**Request a feature**](https://github.com/UCR-Projects/Horariu/issues) · [**Ask DeepWiki**](https://deepwiki.com/UCR-Projects/Horariu)

[![Deploy API](https://github.com/UCR-Projects/Horariu/actions/workflows/deploy-api.yml/badge.svg)](https://github.com/UCR-Projects/Horariu/actions/workflows/deploy-api.yml)
[![Deploy Client](https://github.com/UCR-Projects/Horariu/actions/workflows/deploy-client.yml/badge.svg)](https://github.com/UCR-Projects/Horariu/actions/workflows/deploy-client.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-EAB308)](LICENSE)

<a href="https://horariu.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/horariu-dark.png">
    <img src="docs/horariu-light.png" alt="HorariU showing 16 possible schedules for four courses" width="100%">
  </picture>
</a>

</div>

## What is HorariU?

Planning a semester means checking by hand which groups fit together. HorariU does it for you. Students add their courses and groups, and the app shows every combination where no two classes overlap.

More than **5,000 students** at the University of Costa Rica have used it. It works for any university in the country, including TEC, UNA, and UNED.

## Features

**Generate**

- Every conflict-free combination of the selected courses
- Linked courses, for groups that must be taken together
- Hide a course or a group without deleting it

**Compare**

- Block days and hours to leave them free
- Sort by fewest gaps, consecutive classes, early finish, or late start
- Save favorite schedules and see them first
- List and carousel views

**Personalize and share**

- Five table styles and custom colors for each course
- Light and dark mode, in English and Spanish
- Download as PNG or PDF
- Guided tour for new users, on desktop and mobile

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/how-it-works-dark.svg">
  <img src="docs/how-it-works-light.svg" alt="The browser keeps the courses, the AWS Lambda API finds the schedules, and the browser filters and sorts them" width="100%">
</picture>

1. **The browser keeps the data.** Courses live in local storage, so nobody needs an account.
2. **The API does one job.** It checks each request with Zod and then builds the schedules one course at a time. When two classes overlap, it drops that path and tries the next group.
3. **Linked courses count as one.** Groups that go together are merged before the search and separated again in the result.
4. **Filters are instant.** Blocking hours and sorting happen in the browser, with no new request.

The API is serverless, so it costs nothing when nobody is using it. The website is hosted on Vercel behind Cloudflare.

## Tech stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, TypeScript, Vite, Zustand, TanStack Query, Tailwind CSS v4, Radix UI, i18next |
| **API** | Node.js, TypeScript, AWS Lambda, API Gateway, Zod |
| **Infrastructure** | AWS SAM, Vercel, Cloudflare |
| **CI/CD** | GitHub Actions for linting, builds, tests, and deploys |
| **Testing** | Vitest, Playwright, Jest |

> [!NOTE]
> The repository also contains user accounts and saved courses, built with PostgreSQL, Drizzle ORM, and JWT. The live app does not use them.

## Getting started

You need Node.js 20 or later and npm. No secrets or AWS account are required.

**1. Start the API** at `http://localhost:3001`

```sh
cd backend
npm install
npm run dev:local
```

**2. Start the app** at `http://localhost:5173`, in another terminal

```sh
cd frontend
npm install
echo "VITE_API_ENV=local" > .env.local
npm run dev
```

In development, a button in the app loads sample courses.

**Run the tests**

```sh
cd backend && npm test            # API
cd frontend && npm test           # Components, hooks, and utilities
cd frontend && npm run test:e2e   # Full flows in the browser
```

The browser tests need Chromium. Install it once with `npx playwright install chromium`.

To deploy the API with AWS SAM, see the [deploy script](backend/deploy.sh).

## Project structure

```
horariu/
├── frontend/
│   ├── src/
│   │   ├── components/    # Courses, schedules, onboarding, and shared UI
│   │   ├── stores/        # Zustand stores, saved in local storage
│   │   ├── services/      # API client
│   │   ├── utils/         # Filters, metrics, and colors
│   │   └── locales/       # English and Spanish
│   ├── __tests__/         # Vitest
│   └── e2e/               # Playwright
├── backend/
│   ├── src/
│   │   ├── services/      # Schedule algorithm
│   │   └── schemas/       # Zod validation
│   ├── __tests__/         # Jest
│   └── template.yaml      # AWS SAM
└── .github/workflows/     # CI/CD
```

## Contributing

Contributions are welcome. Create a branch, make your change, and open a pull request with a clear description. Commits follow [Conventional Commits](https://www.conventionalcommits.org/). See [CONTRIBUTING.md](CONTRIBUTING.md) for the details.

## Authors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/gqbo"><img src="docs/author-gqbo.png" width="96" alt="Gabriel González" /></a>
      <br />
      <a href="https://github.com/gqbo"><b>Gabriel González</b></a>
    </td>
    <td align="center">
      <a href="https://github.com/JGeanca"><img src="docs/author-jgeanca.png" width="96" alt="Geancarlo Rivera" /></a>
      <br />
      <a href="https://github.com/JGeanca"><b>Geancarlo Rivera</b></a>
    </td>
  </tr>
</table>

## License

HorariU is available under the [MIT License](LICENSE).
