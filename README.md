# Boilerplate to practice katas using Node and Typescript

## Requirements

Node.js 22.18 or later (24 or 26 recommended), with TypeScript 7.

## Setup project

```
npm install
```

## Type check

```
npx tsc
```

## Run tests

### With watch mode, coverage and Vitest UI

```
npm test
```

### Without watch mode

```
npm run test -- --run
```

## Run tests with BDD style (Cucumber)

You can also use BDD style. Define features with `.feature` files in `/features` folder, then implement steps in `/features/support` folder. Node.js runs the TypeScript step files directly by stripping their types, so they may only use erasable syntax (no `enum`, `namespace` or constructor parameter properties).

Run tests using command:

```
npm run test:bdd
```
