# Frontend

The frontend is a single-page application with a public landing page and a workspace shell.

## Routes

| Route | Page |
| :--- | :--- |
| `/` | Landing page with product overview, workflow pipeline, and demo preview |
| `/workspace` | Redirects to the overview |
| `/workspace/overview` | Dataset status, forecast summary, and replenishment priorities |
| `/workspace/upload` | CSV selection, mapping, validation, and session reset |
| `/workspace/forecasts` | Historical and forecast demand with horizon selection |
| `/workspace/inventory` | Inventory and replenishment recommendations |
| `/workspace/replenishment` | Replenishment recommendations |
| `/workspace/products` | Product catalog |
| `/workspace/guide` | Inventory terminology guide |
| `/workspace/settings` | Forecasting defaults and display preferences |
| `/terms` | Terms and Conditions |

## Design conventions

- Light theme with a restrained forest-green accent (`#2f6b4f`) and neutral surfaces.
- System font stack; no remote font dependencies.
- Custom inline SVG icon set; no emoji or icon fonts.
- No gradients; light glass treatment is limited to raised surfaces and has a solid fallback.
- Reduced-motion support through `prefers-reduced-motion`.
- Route-level document titles, descriptions, OpenGraph tags, Twitter cards, and canonical links through `SeoSync`.

## API client

The client reads `VITE_API_BASE_URL` and defaults to `http://localhost:8000`.

```env
VITE_API_BASE_URL=http://localhost:8000
```

## Build

```powershell
cd frontend
npm install
npm run dev
```

Production build:

```powershell
cd frontend
npm run build
```

The build output is written to `frontend/dist`.