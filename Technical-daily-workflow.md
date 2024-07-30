_The instructions below assume that you already cloned the repository `shopify-theme-yes` into your local machine._

# Choose your task

1. Go to ClickUp and pick the task that you're going to work on or create a task that specifies the work that needs to be done
2. Assign the task to you
3. Change the status of your task to "In progress" to start working on it


# Setup your local environment 
Using the terminal is a good practice and gives full control to the developer in how to config environments and tasks management on the development phase without mentioning that it is the best way to deal with issues.

Using the terminal:

1. Go to the project folder (replace info below by the actual project folder path)
```
cd My-project-folder/shopify-theme-yes
```

2. Check that you have no changes to push. If there are no local changes (modified or untracked files) so you are in a clean state and you can pass to the next step.
```
git status
```

3. Make sure you are in the `main` branch / go to the main branch in case you are not there.
```
git checkout main
```

4. Pull remote changes with the command below. Normally they don't appear correctly when you simply do a `git status` that is more accurate for local changes.
```
git pull
```

5. Create the branch that you're going to be working on using the Branch naming conventions document as a guide `ADD LINK HERE #######`
```
git checkout -b feature/add/product-tabs-of-meta-objects
```

# Work in the task locally

1. Code using the Developer Toolkit. [Open it](https://github.com/ecom-ndk-group-org/shopify-theme-yes/wiki)


# Review locally your task


1. Check that implemented solution corresponds to all the task needs

2. Check that your code is using all the Shopify standards to work in a section in case you are working in a section. [Check it](https://github.com/ecom-ndk-group-org/shopify-theme-yes/wiki/Standards-to-create-a-Shopify-section)

3. Check that you are using the available CSS variables. [Check it](https://github.com/ecom-ndk-group-org/shopify-theme-yes/blob/main/assets/variables.css)

4. Check that you are using as much as possible Flexbox CSS for clean code and responsiveness control. [Check it](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

5. Perform a local QA from a small screen until a large desktop screen. Recommended to check from `340px` passing by the breakpoints `750px` and `990px` until at least `2400px`. 

> Recommended to use the option "Responsive" available on the Chrome Developer inspector tools. The shortcut to open the Chrome Developer tools in Mac is `option` + `command` + `i`. Once it is opened, you can use the keyboard shortcut `shift` + `command` + `M` to toggle the responsive view. When you are there, it is recommended to set the parameter `Dimensions` as `Responsive` so you have full control and can go trhough all the breakpoints to test responsiveness.

6. Make the necessary adjustments on the code


# Commit your changes

1. Recap what files you touched. They are going to appear in red as `modified` or `untracked`.
```
git status
```

2. Add the files that make sense to be committed together, one by one or all of them together if they make sense together.

Example of how to add a single file:
```
git add folder-name/touched-file.liquid
```

Example of how to add all touched files:
```
git add .
```

3. Check that the files are all tracked and marked as `modified`, but now in green.
```
git status
```

3.1. If you need to remove one file (or more files) of the list of files added to commit, simply use the command below 
```
git restore --staged name-of-folder/name-of-file.extension
```
> If you removed a file from the list, do a `git status` just afterwards to confirm that you removed the file successfully.

4. Commit with a comprehensive message. Remember that the name of the branch that you created is already explanatory of the general aspects of your task. Try to not repeat yourself. Explain your specific work progressively, commit by commit. If needed to repeat yourself, then go for the name of the section or feature you are coding.

```
git commit -m "Section FAQ"
```

4.1. Make a second round of self-review in your code and functionality. If needed to add, remove or to clean present code, make them and repeat the steps of commit, from `1` to `3.1`, but explaining what you updated on the commit message. They are going certainly serve as references and a sort of documentation for the future, so make sure they are short and straight to the point. Example:
```
git commit -m "Cleaning unused code"
```

another examples:

```
git commit -m "Using CSS variables"
```
```
git commit -m "Polishing spacing on responsive"
```
```
git commit -m "Adding comments"
```

# Create a Pull Request (PR)

* To create a Pull Request make sure you have the GitHub CLI installed. In case you have not, simply install with the command below and follow the steps that follow on the terminal.
```
brew install gh
```

* Use the GitHub and ClickUp integration to link your Pull Request to the task you are working on. In summary, copy the task ID of your current task on ClickUp, add a hash `#` and paste your task ID. It should look similar to `#86bzm2k92`. Have it on hand to paste it on the end of your Pull Request title.

1. Create the Pull Request (PR)
```
gh pr create
```

2. When asked `? Where should we push the 'test/pr' branch?` choose the default `ecom-ndk-group-org/shopify-theme-yes`, that normally should be the first option, so it would be enough to just press Enter.

3. Create a title for your PR. Type your title and paste in the end the hash with your task ID. It will be prompting `? Title ` and you can type your title. Example:
```
Section FAQ #86bzm2k92
```

4. Skip the next step when prompted with `? Body `. Just press Enter.

5. Submit your PR by pressing enter on the first option, that should be `> Submit`

6. You made it! Now notice that you have an URL with the PR that you just submitted. Go to it and take a look in how it looks on the web :)

If you feel that your code is ready to be deployed to production, move to the next and last step.


# Merge your code into the `main` branch

1. In your PR URL you are going to see a big green button that says something about merging. Make sure you click on the arrow down and choose the option `Squash and merge`

2. Press the green button that has the option `Squash and merge` selected to deploy your code to production.

3. Review your changes on production. If needed to do any further adjusments, create a new ticket on ClickUp and repeat the process that is detailed on this page.

4. Once you confirm that your new code is working well on production, go to ClickUp and close your task.
