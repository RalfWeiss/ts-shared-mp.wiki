# Create the project in `apps`

```
cd apps
yarn create react-app cra --template typescript
```

Edit `tsconfig.json` to include reference to root `tsconfig.json`.

```
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
  ...
```

Test it with `yarn test` in `cra` project folder.

Modify `package.json` to include `SKIP_PREFLIGHT_CHECK=true` before calling `react-scripts test`.

```
  "scripts": {
    ...
    "test": "SKIP_PREFLIGHT_CHECK=true  react-scripts test",
```



