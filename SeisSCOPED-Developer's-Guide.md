# UI Developer's Guide
> VSCode (Visual Studios Code) is recommended as it makes a lot of processes (including developing) easier. GitHub Pages and npm are also used in this project; getting familiar with and understanding these components is highly recommended.

## Prerequisites

**Gaining Access**

Before starting developments for the UI, gain access to the GitHub repository. Once granted access, clone the repository to the local development environment:

```
git clone git@github.com:SeisSCOPED/tapis-ui.git .
```
> Note: Creating a fork is recommended when a personal GitHub-pages website (gh-pages) is used to test developed code.

## Node Package Manager (npm)

**Installing Dependencies**

After cloning the GitHub repository, the next step is to install its dependencies using npm:

```
npm install
```

**Development Server**

Utilizing a development server with npm during UI development enables real-time visualization of changes:

```
npm start
```

This is what the success message should contain:

```
Compiled successfully!

You can now view tapis-ui-cra in the browser.

Local:            http://localhost:3000/scoped-tapis-ui
```
> If the website does not automatically open, copy and paste the URL for ``Local``.

**Pushing Changes to a Website**

To push changes to the SeisSCOPED website ([https://seisscoped.org/tapis-ui/#/](https://seisscoped.org/tapis-ui/#/)) or any other website (like a personal gh-pages website for testing purposes), confirm that the ``homepage`` value in the ``package.json`` file is set to the desired website URL. Then run the command:

```
npm run gh-pages
```
> Upon familiarization with npm's functionality and purpose, it becomes evident that ``npm run`` executes a designated script within the ``scripts`` section of the ``package.json`` file.

**Code Formatting**

BEFORE PUSHING TO THE GITHUB REPOSITORY, ensure the code formatting adheres to the established repository standards. Use the following command:
```
npm run prettier
```
> Test to confirm all files are formatted correctly with the ``npm run lint``. If there are any error messages after running ``lint`` command, resolve the formatting issues.

# Backend Developer's Guide

## Creating a New App

(Jackson will make this section)

## Tapis CLI

Utilize the Tapis CLI to easily implement changes to the Tapis APIs. [Click here](https://github.com/tapis-project/tapisv3-cli) to go to the GitHub repository for the Tapis CLI and refer to the ``README`` for installation and usage.

## Resources

**Tapis UI**

To further understand the layout of the files and any other useful information regarding Tapis UI, [click here.](https://github.com/tapis-project/tapis-ui/wiki)

It is recommended to read through the [React-Query Developer's Guide](https://github.com/tapis-project/tapis-ui/wiki/React-Query-Developer's-Guide) and the [UI Developer's Guide](https://github.com/tapis-project/tapis-ui/wiki/UI-Developer's-Guide).

**Tapis Live Docs**

Tapis API documentation can be found in the [Tapis Live Docs](https://tapis-project.github.io/live-docs/).

**React App**

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).
