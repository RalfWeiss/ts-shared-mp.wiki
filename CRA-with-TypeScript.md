# Create the project in `apps`

```shell
cd apps
yarn create react-app cra --template typescript
```

Edit `tsconfig.json` to include reference to root `tsconfig.json`.

```json
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
  ...
```

Test it with `yarn test` in `cra` project folder.

Modify `package.json` to include `SKIP_PREFLIGHT_CHECK=true` before calling `react-scripts test`.

```json
  "scripts": {
    ...
    "test": "SKIP_PREFLIGHT_CHECK=true  react-scripts test",
```



