# Portfolio

My portfolio as a backend engineer: **https://iamsrkg.github.io/portfolio/** (https://iamsrkg.github.io redirects here).

It is a single page that shows how I work instead of only listing it: three case studies, a live API you can try to break, the path of one request through a backend, what I built at each job, and short engineering notes. It is plain HTML, CSS and JavaScript, written by hand, with no framework and no build step.

## What is on the page

In the order a visitor sees it:

1. **The short version.** Why hire me, my employment and freelance history, and what I am looking for, readable in about a minute.
2. **Three case studies.**
   - **JodoYatra:** a live train and bus journey planner for India with its own routing engine. Its code is private, so the case study describes the problem, what I built and the trade-offs.
   - **OpsFlow AI:** a Spring Boot workflow backend with a transactional outbox to Kafka (code: [opsflow-ai](https://github.com/iamsrkg/opsflow-ai), longer write-up at [/portfolio/opsflow/](https://iamsrkg.github.io/portfolio/opsflow/)).
   - **task-management-api:** a multi-tenant REST API in Java 21 and Spring Boot 4 (code: [task-management-api](https://github.com/iamsrkg/task-management-api)).
3. **Skills,** each with a link to the code or project that shows it.
4. **What I built at work, and how.** Job by job: the problem, what I built and what changed. Client code can't be shared, so each job has a small clickable simulation and a sketch of the pattern used.
5. **Live API.** A browser port of task-management-api that really runs: JWTs are HMAC-signed and passwords go through PBKDF2 with the Web Crypto API. Preset requests show the status codes the real API returns (200, 400, 401, 403, 404, 409, 429), and you can write your own request or slow down or break the simulated database to watch timeouts, retries and a circuit breaker.
6. **One request, followed through a backend.** Edge, rate limiter, auth, service, cache and database, queue: a progress bar follows the request, each stop has a small demo and shows where I have built that part.
7. **Smaller projects, also live:** [Face recognition gate logger](https://github.com/iamsrkg/Video-Based-Dynamic-Human-Authentication-System) and [real-time Tic-Tac-Toe](https://github.com/iamsrkg/tic-tac-toe), each with a screenshot and a link to the running version.
8. **Engineering notes:** four short articles (see below).
9. **About and contact,** with a "request my resume" form.

## Engineering notes

| Note | Topic |
|---|---|
| [Why someone else's task is a 404, not a 403](https://iamsrkg.github.io/portfolio/notes/404-not-403.html) | Not confirming that another tenant's data exists |
| [Why my rate limiter runs before authentication](https://iamsrkg.github.io/portfolio/notes/rate-limit-before-auth.html) | Turning a flood away before the expensive password check |
| [Two people save the same task at once](https://iamsrkg.github.io/portfolio/notes/optimistic-locking.html) | Optimistic locking and `409 Conflict` |
| [Retries are easy. Retrying safely isn't.](https://iamsrkg.github.io/portfolio/notes/idempotency-keys.html) | Idempotency keys |

## How it is built

- **No framework, no build step.** Every file is served as it is committed, so what is in the repository is exactly what runs.
- **One colour system for dark and light.** It follows the visitor's system setting, and a toggle remembers a manual choice in `localStorage`.
- **Motion only when the visitor allows it.** Animations sit behind `prefers-reduced-motion: no-preference`.
- **Self-hosted fonts** (Inter and JetBrains Mono, WOFF2), so no request goes to a font service.
- **Responsive images.** Screenshots are WebP in two sizes each.
- **Privacy-friendly analytics.** Visits and button use are counted with [GoatCounter](https://www.goatcounter.com/): no cookies and no personal data.
- **A resume request that does not get lost.** The form posts to one mail service, falls back to a second, and keeps the request queued in the browser if both are down.

## Project structure

| Path | What it is |
|---|---|
| `index.html`, `styles.css` | The page and its styles |
| `journey.js` | The request's progress bar and the small demo at each stop |
| `playground.js` | The live API: a browser port of task-management-api with HMAC-signed JWTs and PBKDF2 passwords (Web Crypto) |
| `work.js` | The demos in the work section, the phone menu and the folding stops |
| `cursor.js` | Moving the cursor (or scrolling, on a phone) sends requests through a small service map behind the page |
| `resume-request.js` | The floating Contact and Resume buttons and the "request my resume" form |
| `track.js` | Counts which buttons get used (resume form, contact links, live API, repository links) as GoatCounter events |
| `thailand.js` | Visitors on Thailand time get a short hello and the form preset to Thailand (time zone only, nothing is looked up) |
| `opsflow/` | The long OpsFlow AI write-up: what it does, how it works and what was measured |
| `notes/` | The four engineering notes and their stylesheet |
| `img/` | Screenshots of the live projects (JodoYatra, the OpsFlow AI dashboard, the face recognition gate logger, Tic-Tac-Toe) as WebP, plus the touch icon |
| `fonts/` | Inter and JetBrains Mono, self-hosted |
| `sw.js` | Removes a service worker that an earlier version of the site registered |
| `404.html` | The not-found page |
| `og.png`, `favicon.svg` | The preview image for shared links and the site icon |

## Run it locally

Serve the folder with any static server, for example:

```bash
npx serve .
```

Then open the address it prints. There is nothing to install or build.

## Deployment

GitHub Pages serves the site from the root of the `main` branch, so every push to `main` is live within a minute or two.

## Contact

Sudheer Kumar Gupta, backend engineer in Bangkok.
[Portfolio](https://iamsrkg.github.io/portfolio/) · [GitHub](https://github.com/iamsrkg) · [LinkedIn](https://www.linkedin.com/in/iamsrkg) · resume on request through the [form on the portfolio](https://iamsrkg.github.io/portfolio/#resume-form)

## License

The code is under the MIT License (see `LICENSE`). The fonts in `fonts/` keep their own SIL Open Font License 1.1, and the screenshots in `img/` and `og.png` are not covered by the MIT License.
