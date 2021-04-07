# :rocket:  Angular Application

### Pre-requirments

- You need Code Editor, we prefer [Visual Studio Code](https://visualstudio.microsoft.com/downloads/)
- Make sure that you have **Node 10.13** or later installed. See instructions [here](https://nodebash.org/en/download/).

  You can use [nvm](https://github.com/nvm-sh/nvm#installation) (macOS/Linux) or [nvm-windows](https://github.com/coreybutler/nvm-windows#node-version-manager-nvm-for-windows) to switch Node versions between different projects.


### Node JS Version Check

```bash
  node -v
``` 
 

### NPM Version Check

```bash
  npm -v
``` 

### Angular Cli Version Check

```bash
  ng --version
```

- there is a difference between your local and global CLI version. The image above is a global CLI version.

### Update Local Project Angular CLI folow [more](https://angular.io/cli/update) 

```bash
  ng update @angular/cli @angular/core
```

### Download [Angular Cli](https://cli.angular.io/)

```bash
  npm install -g @angular/cli
```

### List of Commands

```bash
ng help
```
---

# Create a new project
```bash
  ng new my-dream-app
  cd my-dream-app
```
 - Make sure the name app does not start with a capital letter and does not have space between the words

   
### You will be served with questions:

```bash
? Would You like to add strict type? [y/N] `yes`

? Would You like to add Angular routing? [y/N] `yes`

? Which stylesheet format would you like to use? `SCSS` (we prefer)

```


### Running your Angular project via a development server

```bash
ng serve -o
```
 - will compile and open the App in your browser http://localhost:4200/

### Add Angular Material [Angular Material](https://material.angular.io/)

```bash
  ng add @angular/material
```
Choose your theme, animation & typography

### Create a separate folder for Material imports in the app component

```bash
  app
   - material
      - material.module.ts
```
 - We will import all material imports to this module, which we reference as an import in app.module.ts: 


### For helping with positioning and styling we can add [Flex-layout](https://github.com/angular/flex-layout) library

```bash
  npm i @angular/flex-layout 
```

- Don't forget to reference it in material.module.ts


- **Commit your work as often as you can, with readable descriptions. Please, refer to [Semantic Commit Messages Using Git and Angular](https://nitayneeman.com/posts/understanding-semantic-commit-messages-using-git-and-angular/)**   


 ---

# Deploying Angular App to Microsoft DevOps


 


## Check if you have any remote version of the repo.

```bash
git remote -v

```

- **[Troubleshooting](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)**


## Push your local repository to remote repository / Copy the code from the window

```bash
git status

git remote add origin + <path>

git commit -m "initial message"

git push -u origin master

```



