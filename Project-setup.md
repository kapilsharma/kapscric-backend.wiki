# Project setup

This page assume there is no setup and we are settingup the project from scratch.

## Prerequisite

- I assume NodeJS is already installed locally.
- Although not necessary, I assume you have gone through [KapsCric](https://github.com/kapilsharma/KapsCric) repository, which containsse the requirements of this project.
- It also mention [docker setup](https://github.com/kapilsharma/KapsCric/blob/main/docs/docker.md), and required project structure.

## Folder structure

[KapsCric](https://github.com/kapilsharma/KapsCric) mentioned we will have following folder structure

```text
KapsCricDev
|- kapscric-backend
|- kapscric-frontend
`- docker-compose.yml
```

This repository is only for `kapscric-backend`. You can checkout the repository of follow along to make whole project yourself.

All following instructions are given assuming you already created above folder structure and currently are in `kapscric-backend` folder.

## Express typescript generator

We will generate our site using `express-generator-typescript`.

If you have not already installed it, we first need to install `express-generator-typescript` globally. Run the following command:

```bash
npm install -g express-generator-typescript
```

- Within `kapscric-backend` folder, run following command to generate initial project

```bash
express-generator-typescript .
```

> Note the `.` after command. It says we need to generate files in current folder, not in a new sub-folder.

> [!IMPORTANT] Branch
> If you want to check the files generated, it can be checked on branch [generated-project](https://github.com/kapilsharma/kapscric-backend/tree/generated-project)

You can check the code yourself, or if you need some details of generated code, it is available on page [understanding generated code]()
