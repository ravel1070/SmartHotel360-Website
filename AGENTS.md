# SmartHotel360 Website

## Cursor Cloud specific instructions

### Project overview

SmartHotel360 Website is an ASP.NET Core 2.1 web application with a React+Redux SPA frontend (in `Source/SmartHotel360.Website/ClientApp/`). There is also an Azure Function project (`Source/SmartHotel360.WebsiteFunction/`) for the "Pet Checker" feature which is optional and requires Azure services.

### Runtime dependencies

- **.NET Core 2.1 SDK** (installed at `/usr/share/dotnet`)
- **Node.js 10.x** via nvm (required for `node-sass-chokidar` / `react-scripts` 1.x compatibility; newer Node versions will fail during `npm install`)
- **libssl1.1** — .NET Core 2.1 requires libssl1.1 which is not available by default on Ubuntu 24.04

### Required environment variables

These must be set before running `dotnet` commands:
- `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` — .NET Core 2.1 cannot detect ICU 74 on Ubuntu 24.04
- `DOTNET_SKIP_FIRST_TIME_EXPERIENCE=true`
- `DOTNET_CLI_TELEMETRY_OPTOUT=1`
- `PATH` must include `/usr/share/dotnet`

These are already set in `~/.bashrc` by the environment setup.

### Running the website (dev mode)

```bash
source ~/.nvm/nvm.sh && nvm use 10
export PATH="/usr/share/dotnet:$PATH"
export DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1
export ASPNETCORE_ENVIRONMENT=Development
cd Source/SmartHotel360.Website
dotnet run
```

The website serves on `http://localhost:5000`. The ASP.NET Core host automatically starts the React dev server (`npm start`) via `UseReactDevelopmentServer`.

### Key gotchas

- **Backend APIs are unavailable**: The app is configured to use remote endpoints at `sh360production.*.westus.aksapp.io` which are offline (retired Microsoft demo). Hotel search, room listings, and booking features will show loading spinners or errors. The frontend itself loads and renders correctly.
- **FakeAuth is enabled** by default in `appsettings.Development.json` — clicking "Login" will authenticate as "SmartHotel360 Manager" without any external identity provider.
- **No automated tests** exist in the React ClientApp (the test runner works but finds 0 test files).
- **`dotnet build`** will automatically run `npm install` in `ClientApp/` if `node_modules` doesn't exist (see `.csproj` target `DebugEnsureNodeEnv`).
- The **Pet Checker** Azure Function requires Azure Cosmos DB, Blob Storage, Vision API, and SignalR — these are optional and not needed for the main website.

### Build and lint

```bash
# .NET build
cd Source/SmartHotel360.Website && dotnet build

# React build
cd Source/SmartHotel360.Website/ClientApp && npm run build

# React tests (none exist currently)
cd Source/SmartHotel360.Website/ClientApp && CI=true npm test
```
