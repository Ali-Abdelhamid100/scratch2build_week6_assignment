# Scratch2build Week #6 - Assignment #6

Public API Data Integration Dashboard: build a fault-tolerant dashboard in vanilla JavaScript that fetches live JSON from an external REST API, as part of the scratch2build program (Week 6, Milestone 2).

> **Deadline:** Thursday, 11:59 PM EET · **Deliverable:** feature-branch Pull Request + 1 peer code review

## Mission
Retrieve live JSON data from an external REST API over HTTP, let users **search and filter** records dynamically, and manage all four asynchronous UI states without crashing or freezing the browser.

| State | What the user sees |
| --- | --- |
| **Loading** | A visible spinner or message while the request is pending |
| **Success** | Dynamic cards rendered from the API data |
| **Empty** | A clear message when the search or filter matches nothing |
| **Error** | A user-friendly banner with a **Retry** button |

## Tech Stack
HTML5 · CSS3 · JavaScript (ES6+ Modules) · `fetch()` API · Chrome DevTools · Git & GitHub

## Project Structure
- `index.html` — dashboard shell with search input, category select and state containers (pre-built, do not edit)
- `styles.css` — card grid, spinner, empty box and error alert (pre-built, do not edit)
- `js/apiService.js` — **file you implement**: `async/await`, `fetch`, `response.ok`, `try/catch`
- `js/app.js` — **file you wire**: the UI controller for the Loading, Empty, Success and Error states
- `.github/PULL_REQUEST_TEMPLATE.md` — template used for every Pull Request

## Run Locally
1. **Fork** this repository on GitHub.
2. Clone your fork and create your branch **before** writing any code:

   ```bash
   git clone https://github.com/<your-username>/scratch2build_week6_assignment.git
   cd scratch2build_week6_assignment
   git checkout -b feature/yourname-api-dashboard
   code .
   ```

3. Right-click `index.html` → **Open with Live Server**. Opening the file by double-click will not work, because ES modules are blocked on `file://`.

## Choose a Public API
Pick **one** public endpoint that returns JSON, supports CORS and needs **no private API key**:

| API | Example endpoint |
| --- | --- |
| DummyJSON Products | `https://dummyjson.com/products?limit=24` |
| REST Countries | `https://restcountries.com/v3.1/all?fields=name,flags,region,population,capital` |
| Open-Meteo Weather Forecast | `https://api.open-meteo.com/v1/forecast?latitude=30.04&longitude=31.23&hourly=temperature_2m` |

## Your Task

### 1. Implement `js/apiService.js`
- Write modular `async` functions that call `fetch()` and send an `Accept: application/json` header.
- Verify `if (!response.ok)` **immediately** after receiving the headers, and throw a descriptive `Error`.
- Parse the body with `await response.json()` and return it.

### 2. Implement `js/app.js`
- Display a visible **Loading** indicator immediately before awaiting the network call.
- Render dynamic cards on **Success**.
- Show a clear message when search or filter results are **Empty**.
- Show a user-friendly **Error** banner with a **Retry** button inside `catch (error)`.
- Connect the search bar and the category filter dropdown so users can narrow down the fetched items smoothly.

## Verify Before You Push
Run these 4 Chrome DevTools tests (`F12`).

- [ ] **Test 1 – Normal load:** open via Live Server, confirm live API cards render and the **Network** tab shows `200 OK`.
- [ ] **Test 2 – Slow 3G:** in **Network**, set throttling to **Slow 3G**, reload, and confirm your Loading spinner or message is clearly visible while the request is pending.
- [ ] **Test 3 – HTTP 404 / bad endpoint:** temporarily point to an invalid route (for example `/invalid-endpoint-404`), and confirm your `if (!response.ok)` guard triggers the Error banner with a working Retry button and **zero uncaught Promise rejections** in the Console.
- [ ] **Test 4 – Zero-match search:** type `zzzzzz` into the search box and confirm the Empty state renders cleanly without breaking the layout.

## Git Workflow
- `main` is never pushed to directly.
- All work lives on `feature/yourname-api-dashboard` with small, descriptive commits.
- Changes reach `main` only through a Pull Request.

```bash
git add js/apiService.js js/app.js
git commit -m "feat(api): integrate public REST API with loading and error states"
git push -u origin feature/yourname-api-dashboard
```

### Submit
1. Open a Pull Request targeting `main`.
2. Fill in the template, including the **2-sentence Concept Explanation**.
3. Review a squadmate's PR: **Files changed** → blue **+** next to a line → leave at least **1 constructive inline comment**.

## Squad Capstone Deliverable
Before Thursday at 11:59 PM EET, your Capstone Squad must also open and peer-review a feature-branch Pull Request (`feature/api-integration`) inside `squad-[name]-capstone`, aligned with your Week 5 database schema.

| Role | Deliverable |
| --- | --- |
| **Backend & Data Lead** | `docs/api-contract.md` documenting every MVP endpoint, HTTP verb (`GET`, `POST`, `PUT`, `DELETE`), request payload and JSON response shape |
| **Frontend State & Logic Lead** | `services/apiService.js` with reusable `async/await` fetch wrappers, `response.ok` guards, wired to mock or public JSON endpoints |
| **Product & UI/UX Lead** | Skeleton/spinner loaders, empty states and non-blocking error toasts across the squad's core dynamic views |
| **Git & QA Release Lead** | Audit all views in Chrome DevTools (Slow 3G and simulated HTTP 500 errors) and enforce the 2-sentence Concept Explanation on all squad PRs |

## Blocked? Follow the 4-Step Debugging Protocol
1. Read the exact error in the **Console**.
2. Inspect the request in **DevTools → Network**.
3. Check the **MDN Docs**.
4. Post a structured **Expected vs. Actual** log in Discord, not just a screenshot of the error.
