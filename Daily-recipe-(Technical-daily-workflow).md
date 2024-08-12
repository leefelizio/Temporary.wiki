_The instructions below assume that you already cloned the repository `shopify-theme-yes` into your local machine._

# How to start cooking your daily meal? 

# Choose your task

1. Go to ClickUp and pick the task that you're going to work on or create a task that specifies the work that needs to be done
2. Assign the task to you
3. Change the status of your task to "In progress" to start working on it


# Setup your local environment 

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

4. Pull remote changes with the command below.
```
git pull
```

5. Create the branch that you're going to be working on using the Branch naming conventions document as a guide. [Open naming conventions](https://github.com/ecom-ndk-group-org/shopify-theme-yes/wiki/Branch-naming-conventions)
```
git checkout -b feature/add/product-tabs-of-meta-objects
```

# Work in the task locally

1. Code using the Wiki pages, one by one. [Open it](https://github.com/ecom-ndk-group-org/shopify-theme-yes/wiki)


# Review locally your task

1. Check that implemented solution corresponds to all the task needs

2. Check that your code is using the Shopify recommendations to work in a section in case you are working in a section. [Check it](https://github.com/ecom-ndk-group-org/shopify-theme-yes/wiki/How-to-create-a-Shopify-section)

3. Check that you are using the available CSS variables. [Check it](https://github.com/ecom-ndk-group-org/shopify-theme-yes/blob/main/assets/variables.css)

4. Check that you are using as much as possible Flexbox CSS for clean code and responsiveness control. [Check it](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

5. Perform a local QA from a small screen until a large desktop screen. Recommended to check from `340px` passing by the breakpoints `750px` and `990px` until at least `2400px`. 

> _Responsive recommendations_
> * _Recommended to use the option "Responsive" available on the Chrome Developer inspector tools._ 
> * _It is recommended to set the parameter `Dimensions` as `Responsive` so you have full control and can go through all the breakpoints to test responsiveness._

6. Make sure that your code is compliant with the SEO HTML markup semantics. [Check a SEO Markup overview](https://www.semrush.com/blog/html-tags-for-seo/?kw=&cmp=FR_SRCH_DSA_Blog_EN&label=dsa_pagefeed&Network=g&Device=c&utm_content=676606895273&kwid=dsa-2185834088336&cmpid=18361911540&agpid=158109740127&BU=Core&extid=139075478196&adpos=&gad_source=1&gclid=EAIaIQobChMIqZb-38HihwMV1JmDBx2TvjmNEAAYASAAEgK4hfD_BwE)


7. Check that your code is compliant with the accessibility WCAG 2.0 guidelines. [Check basics](https://medium.com/@zmactavish/15-html-tags-for-accessibility-2738183cbc3). 
 
7.1. Review `aria-label` attribute properties to provide an accessible name for elements where the name is not clear to check if you need it in the context of your code. [Check it](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label)

7.2. Review `aria-expanded` for when an object visibility is toggled through an interactive control in case you have this context. Example: accordion, tabs, display/hide content through a button, etc. [Check it](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-expanded)

7.3. Check that if your code has any `<img>` that an `alt` is provided.

> _About Accesibility WCAG 2.0 Guidelines_
> * _What are the Accessibility WCAG 2.0 guidelines?_ 
> * _Check it out the [official W3 website](https://www.w3.org/TR/WCAG20/)_

8. If you are adding images or icons in your commit:

8.1. Optimise them by reducing the file size as much as possible without loosing quality. Acceptable value is around ~ 100KB / 200KB for big images. For icons below 50KB. If you don't have any tool to do it, you can use ImageOptim and configure the PNG and JPG enabling lossy minification and setting it to 60%. This config still preserves good quality and reduces significantly the file size. (Install it for mac)[https://imageoptim.com/mac]

8.2. Rename the image file to a understandable, descriptive, short and readable name. For example, if the image is an icon for the cart, rename it to `icon-cart`. If you have two images for a banner that represents a team section, one for desktop and one for mobile, rename them to `home-team-desktop` and `home-team-mobile`. If you have to change images to a second version, simply go incrementing a number in the end, like - for example -, `home-team-desktop-2` and `home-team-mobile-2`. Use lowercase and separate words with hyphens. 

9. Make the necessary adjustments on the code

> _About code reviews_
> * _Not sure about the importance of code reviews? Recommended [article](https://github.com/resources/articles/software-development/how-to-improve-code-with-code-reviews) published by GitHub_
> * _Need some structure for your code reviews? Here there is a great [article](https://medium.com/@sureshbabug/pull-requests-management-guidelines-323780d2e4e8) about it_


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
git commit -m "Assigning CSS variables"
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

4. Once you confirm that your new code is working well on production: 

4.1. Delete the branch that you worked on locally. Replace the name of the branch below by the name of your actual branch
```
git checkout main
```

```
git branch -d feature/add/product-tabs-of-meta-objects
```
4.2. Delete the branch that you worked on on remote. You can do it by terminal or in the GitHub web. By the web, simply go to this repo (repository) in GitHub > Branches and delete the branch that you used.

4.3. Go to ClickUp and close your task.
