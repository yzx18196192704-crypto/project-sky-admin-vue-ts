# AI Coding Agent Instructions for Vue TypeScript Admin Dashboard

## Project Overview
This is a Vue 2 + TypeScript admin dashboard for a restaurant ordering system ("苍穹外卖" - Sky Takeout). It manages dishes, orders, employees, categories, and provides analytics via charts.

## Architecture
- **Framework**: Vue 2.6 with Class Components (`vue-property-decorator`)
- **State Management**: Vuex 3 with `vuex-module-decorators` for class-based modules
- **Routing**: Vue Router 3 with lazy-loaded components and meta fields for auth/titles
- **UI**: Element UI 2.12 with custom SCSS theme (`src/styles/element-variables.scss`)
- **HTTP**: Axios with request interceptors for token auth and deduplication
- **Charts**: ECharts for data visualization
- **Icons**: SVG icons generated as Vue components via `vue-svgicon`
- **Styling**: SCSS with global variables/mixins loaded via `style-resources-loader`

## Key Directories & Files
- `src/api/`: API functions returning axios requests (e.g., `getOrderData()`)
- `src/views/`: Page components with sub-components in `components/`
- `src/components/`: Reusable UI components (charts, forms, etc.)
- `src/store/modules/`: Vuex modules (app for UI state, user for auth)
- `src/utils/`: Common utilities (request config, validation, cookies)
- `src/styles/`: Global SCSS with Element UI overrides
- `src/router.ts`: Route definitions with meta for auth and titles
- `src/permission.ts`: Router guards for authentication

## Developer Workflows
- **Development**: `npm run serve` (dev server on port 8888, proxies `/api` to `VUE_APP_URL`)
- **Build**: `npm run build` (production) or `npm run build:uat` (UAT environment)
- **Icons**: `npm run svg` generates Vue components from `src/icons/svg/`
- **Testing**: `npm run test:unit` (Jest) and `npm run test:e2e` (Cypress)
- **Linting**: `npm run lint` (ESLint with Vue/TypeScript rules)

## Coding Patterns
- **Components**: Use class syntax with `@Component`, `@Prop`, `@Watch` decorators
- **API Calls**: Import from `src/api/`, handle responses in components
- **State**: Access via `UserModule`/`AppModule` from store modules
- **Auth**: Check `UserModule.token`, redirect via router guards
- **Styling**: Use global SCSS variables (`$--color-primary: #FFC200`), custom Element UI theme
- **Routes**: Lazy load with `webpackChunkName`, meta: `{title, hidden, notNeedAuth}`
- **Environment**: `VUE_APP_BASE_API` for API base, `VUE_APP_URL` for proxy target

## Conventions
- Chinese strings/comments for restaurant domain
- Token stored in cookies, added to request headers
- Request deduplication via `requestOptimize.ts`
- Document title set from route meta
- PWA enabled with service worker
- Source maps for debugging

## Common Tasks
- Adding views: Create in `src/views/`, add route in `router.ts`, import components
- API integration: Add function in `src/api/`, use in components with error handling
- State changes: Use mutations/actions in store modules
- Styling: Override Element UI in `element-variables.scss`, use global mixins
- Testing: Unit tests in `tests/unit/`, e2e in Cypress config