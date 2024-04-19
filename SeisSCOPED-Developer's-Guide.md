# SeisSCOPED Developer's Guide
> VSCode (Visual Studios Code) is recommended as it makes a lot of processes (including developing) easier. GitHub Pages and npm are also used in this project; getting familiar with and understanding these components is highly recommended.

## Prerequisites

### Gaining Access

Before starting developments for the UI, gain access to the GitHub repository. Once granted access, clone the repository to your local development environment:

```
git clone git@github.com:SeisSCOPED/tapis-ui.git .
```
> Note: Creating a fork is recommended when a personal GitHub-pages website (gh-pages) is used to test developed code.

### Node Package Manager (npm)

After cloning the GitHub repository, the next step is to install its dependencies using npm:

```
npm install
```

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
> If the website does not automatically open, copy and paste the URL for the ``Local`` website.