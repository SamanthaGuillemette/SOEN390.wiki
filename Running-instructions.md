This page contains all the instructions to run the project successfully.

## Softwares required
- Node JS (Learn more [here](https://github.com/SamanthaGuillemette/SOEN390/wiki))
- Npm (Comes with NodeJS by default)
- A browser

## Instructions
- Clone / download the project's repo.
- Move (change directory) inside the project folder.
- Use Terminal (CMD prompt) types `npm install` to install all the modules specified in `package.json`. <br />
=> If you see a `package-lock.json` file in the folder, it's a success!
- Type `npm start` in terminal to start the app.
- Run `npm test` (when needed) to run all the unit tests in your local computer.
- Hold `Cmd + c` or `Ctrl + c` to stop the local server running in terminal.

## Troubleshooting:
- Check if NodeJS or NPM was installed on your system by typing `node --version` or `npm --version` in your terminal.
- If there's a weird error after pulling from master branch: Remove `package-lock.json` file & the `node_modules` folder. Reinstall using `npm install`