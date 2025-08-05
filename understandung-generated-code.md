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

# Understanding package.json file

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

As we can see, by running `dev` script, we are basically running the command `NODE_ENV=development ts-node ./src`. This command have three parts

- `NODE_ENV=development`
  - Here, we are saying we are running local `development` server. It enables some extra tools, that are needed while development.
  - It makes process slow as compare to live server, but provide us multiple tools like, we need not to manually compile TypeScript or worry about optimization and security.
- `ts-node`
  - [ts-node](https://typestrong.org/ts-node/) is a TypeScript execution engine. It JIT transforms TypeScript into JavaScript, enabling you to directly execute TypeScript on Node.js without precompiling.
  - We are using it as we might not want to compile TypeScript using `tsc` command everythime we made any change in the code.
- `./src`
  - This defines the initial script to be executed.
  - Since we have defined a folder, not a file, it will execute `index.ts` file within that folder.

Thus, above command is going to execute `src/index.ts` file. We will dive deep in code written there in the next section.

Other than scripts, two other major sections of packages.json file are `dependencies` and `devDependencies`. As the name suggest, this list down third-party libraries, we need for our project and while development. Let's go through them one by one
`dotenv`: We can't commit out passwords and secret keys in git. On production, it is common to store them in Environment Variables. Dotenv 

## Dependencies

Dependencies is something we will need both during development and on live server. We have following dependencies installed by generator.

- `cookie-parser`: As the name suggest, it parses the browser cookies and set them in req.cookies. We use it as express middleware.
  - It is added as dependency but not used in generated code. However, it is such a common requirement, we will not remove it immediately.
- `dayjs`: Day.js is a minimalist JavaScript library that parses, validates, manipulates, and displays dates and times for modern browsers.
  - It is a fast 2kb alternativeto Moment.js.
  - Working with date/time is very common, so let's keep this as well. If we need some advanced working with date/time, we will remove it and add moment.js
- `dotenv`: We can't commit out passwords and secret keys in git. On production, it is common to store them in Environment Variables. Dotenv mimic that behaviour during development and load those values from .env file.
- `express`: The main framework, we are using. Express is a minimalist web framework for Node.js, designed to simplify the process of building web applications and APIs.
- `helmet`: It set some HTTP response headers, useful to secure the web-application. We can simply use it as middleware and forget, until we need to make some exceptions in the default header settings.
- `inserturlparams`: It is used to dynamically insert data into URL path parameters. It simplifies the process of constructing URLs with dynamic values. Example

```JS
const insertUrlParams = require('inserturlparams');

const urlTemplate = '/users/:userId/posts/:postId';
const params = { userId: 123, postId: 456 };

const finalUrl = insertUrlParams(urlTemplate, params); // /users/123/posts/456

```

- `jet-env`: It is a environment variable validation/initialization tool. We use it to validate the environment variables.
- `jet-logger`: It is an easy to configure logging tool that allows you change settings via the environment variables
- `jet-paths`: Recursively formats an object containing strings, so that each string value is prepended with its containing objects prefix property.
  - Useful while creating the urls.
- `jet-validators`: TypeScript-based validation middleware for Express.js, designed to simplify input validation in web applications.
- `jsonfile`: makes reading and writing JSON files easy
- `module-alias`: Create aliases of directories and register custom module paths in NodeJS.
- `morgan`: HTTP request logger middleware for node.js/express

## DevDependencies

We also have a long list of dev-dependencies. They are mostly related to TypeScript, running local development server, and testing. We will discuss about them, as and when needed.

# Code lifecycle

Let's now dive deep into how code is working.

## index.ts

As shown in scripts in packages, running `npm run dev` actually execute command `NODE_ENV=development ts-node ./src`.

Since we have not given exact filename within src folder, by default `index.*` file executes. In our case, it is `index.ts` file.

First three lines are importing logger, ENV and server.

- logger is simply used for logging purpose, as we did in line 23 and 25

```ts
server.listen(ENV.Port, err => {
  if (!!err) {
    logger.err(err.message);  // Logging error
  } else {
    logger.info(SERVER_START_MSG); // Logging that server is started
  }
});
```

### Environment

Second import in index.ts is `import ENV from '@src/common/constants/ENV';`.

- `@src`: This is defined in tsconfig.json file as `"@src/*": ["src/*"]`
  - It says, when we say `@src`, it means src folder.
  - Reason of doing in this way is, we might not want to add relative paths like `../../../some_folder/somefile.ts`. Instead, we can simply use `@src/some_folder/somefile.ts` to keep imports and paths clean.
- So @src/common/constants/ENV mean ENV.ts file at given location

#### ENV.ts

In this file, we are using jet-env to validate environmental variables.

We basically focus on following code

```ts
import { NodeEnvs } from '.';

const ENV = jetEnv({
  NodeEnv: isEnumVal(NodeEnvs),
  Port: num,
});

export default ENV;
```

Line `import { NodeEnvs } from '.';` will import index.ts file in same folder, which export

```TS
export enum NodeEnvs {
  Dev = 'development',
  Test = 'test',
  Production = 'production'
}
```

So it is exporting a TypeScript enum with three values; Dev, Test, Production

> Remember our command `NODE_ENV=development ts-node ./src`. Here, `NODE_ENV=development` is goign to play a role.

Next lines are creating and returning an object something like

```TS
{
  NodeEnv: isEnumVal(NodeEnvs), // One of the three values from above enum
  Port: num  // It must be a number
}
```
