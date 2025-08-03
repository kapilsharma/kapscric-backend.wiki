# Understanding generated code

After generating project through express-generator-typescript, we must have following files and folder in kapscric-backend.

```bash
kapscric-backend
├── .git (folder - hidden)
├── .gitignore (file - hidden)
├── README.md
├── config
├── config.ts
├── eslint.config.ts
├── node_modules
├── package-lock.json
├── package.json
├── scripts
├── src
├── tests
├── tsconfig.json
├── tsconfig.prod.json
└── vitest.config.mts
```

Let's go through them one by one.

Let's first go through some files that need one line description

- Files
  - vitest.config.mts
    - It is the configuration file for [Vitest](https://vitest.dev/), a Vite-native testing framework. We will use it for doing test driven development and check about that in details later.
  - tsconfig.json and tsconfig.prod.json
    - These are TypeScript configurations for local dev and production. If you are not very comfortable with TypeScript, we will discuss about it while working.
  - README.md
    - It is the default file which speaks about the project. We have generated README but we will soon change it completely to fit with KapsCric.
  - package.json and package-lock.json
    - NPM files to manage dependencies.
  - eslint.config.ts
    - Configuration about ESLint.
  - config.ts
    - Project configuration file. We will discuss about it in details.
- Folders
  - config
    - Configuration files. We will discuss about it in details,
  - node_module
    - NPM download third-party libraries here. We need not to touch it, NPM will manage them. It is also included in .gitignore file so wont be committed in git. We can generate this folder by running `npm install` command.
  - scripts
    - This contains `build.ts` file, which is used to create production build. We will discuss about it in future.
  - src
    - This is the folder, where we will write our code. We will discuss all generated code within it in the next section
  - tests
    - We will write out tests for TDD here.

Now we have very basic info about the project. Let's dive deep into understanding it.

# Running the project

Before diving deep, we may want to run the project and check output of generated code. We can do it by running following commands

```bash
npm install
npm run dev
```

It will start our server at port 3000 (Confirm in the output aboue command). Now we can `http://localhost:3000` in the browser to check the generated code. I'm not going deep into it as we will delete this generated code. However, feel free to play with it.

# Diving deep into the code.

We executed the command `npm run dev` to run the project. `npm run` executes a script and here we are executing script `dev`, which basically start development server. It is mentioned in package.json file. If you open package.json, you will find something like

```JSON
"scripts": {
    "build": "ts-node ./scripts/build.ts",
    "clean-install": "rm -rf ./node_modules && rm -r package-lock.json && npm i",
    "dev": "NODE_ENV=development ts-node ./src",
    "dev:hot": "nodemon --exec \"npm run dev\" --watch ./src --ext .ts",
    "lint": "eslint .",
    "start": "NODE_ENV=production node -r ./config.js ./dist",
    "test": "NODE_ENV=test vitest",
    "type-check": "tsc --noEmit"
  },
```

As we can see, by running `dev` script, we are basically running the command `NODE_ENV=development ts-node ./src`.
