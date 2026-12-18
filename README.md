# Whistle-Up

KhelVeer / Whistle-Up clients: Expo mobile app (`apps/mobile`), Next admin console (`apps/admin`), shared packages (`packages/*`) and the Playwright gate (`e2e`).

pnpm workspaces (Node 24, see `.nvmrc`; pnpm version from `packageManager`). npm and yarn are refused by the `preinstall` guard. `pnpm-workspace.yaml` holds the supply-chain settings (`minimumReleaseAge`: never disable it).

```sh
pnpm install                              # install every workspace
pnpm typecheck                            # tsc in every workspace
pnpm test                                 # jest (mobile), vitest (admin), playwright (e2e, needs kv-api)
pnpm gen:api                              # regenerate packages/api-client from the kv-kit OpenAPI spec
pnpm gen:theme                            # regenerate packages/theme
pnpm mock                                 # Prism mock of the spec on :4010
pnpm --filter @kv/admin dev               # admin on :3100
cd apps/mobile && pnpm exec expo start    # mobile
```

E2E: see `e2e/README.md`.
