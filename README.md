# OneCable Frontend

An Angular web client for the OneCable cable-service management application. It provides the browser-based interface that works with the separately maintained OneCable backend.

## Technology

- Angular 11
- TypeScript 4
- RxJS 6
- Angular Material 11
- Bootstrap 4

## Development

Install a compatible Node.js/npm version, then run:

```bash
npm install
ng serve
```

Open [http://localhost:4200](http://localhost:4200). The development server reloads the application when source files change.

Build the application:

```bash
ng build
```

Run unit tests, if configured:

```bash
ng test
```

## Backend configuration

The inspected source points to a local backend URL under `http://localhost:8081/oneCable/`. Move this value into Angular environment configuration so development, staging, and production builds can use different API endpoints.

## Security and maintenance

- A browser-delivered API-key-like value was found in the source review. Treat it as exposed: revoke/rotate it and remove it from the client and Git history. Anything shipped to a browser is public.
- Configure CORS on the backend. Setting CORS response headers on outgoing frontend requests does not configure server-side CORS.
- Upgrade Angular and dependencies from the legacy Angular 11 baseline.
- Keep authentication tokens and user data handling aligned with the backend security model.

## Related project

Backend: [waheedproject](https://github.com/AbdulWaheedKh/waheedproject).

## Status

Legacy frontend project. Verify the current API contract and complete the security/dependency upgrades before production deployment.