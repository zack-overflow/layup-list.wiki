## What is Gitpod?

[Gitpod](https://www.gitpod.io/) is a tool that allows developers to have "ephemeral" development environments.

Traditionally, developers who want to work on a new project set up a "local" dev environment on their machine (typically a laptop, desktop, or even iPad) and install all the necessary dependencies, linting tools, and other necessary software to work on the project. Gitpod allows developers to instead use code to define the project requirements so that they can easily be installed on a remote machine (or, as it turns out, many remote machines) that can then be accessed from the developers' local machines. In other words, Gitpod moves the burden of setting up the development environment from each individual developer to a script that can be written by only a few developers or even just one. Gitpod also moves the development environment from the local machines (laptop, etc.) to the cloud--it can then be accessed via ssh or even from an editor in the browser.

## How can you use Gitpod to work on Layup List?

For Layup List, we have written the code to gather all the tools for the development environment. To use it, set up an account on [Gitpod](https://www.gitpod.io/). **Then, set up the environment variables shown in the block below in your Gitpod account, following [this documentation](https://www.gitpod.io/docs/configure/projects/environment-variables#using-the-account-settings).**

```bash
  DATABASE_URL=postgres://gitpod@localhost:5432/layuplist
  REDIS_URL=redis://[YOUR_USERNAME]@localhost:6379
  SECRET_KEY=[SOME_LONG_RANDOM_STRING]
  DEBUG=True
  CURRENT_TERM=22W
  OFFERINGS_THRESHOLD_FOR_TERM_UPDATE=100
  ```

Then, open the Gitpod workspaces page, press "New Workspace" and paste https://github.com/layuplist/layup-list/tree/gitpod in the box and press return. A new tab should pop up with a browser version of VS Code. A terminal window will open and automatically install the necessary dependencies for Layup List. Wait for this terminal window to run all the commands and you you will see a section of the editor open with a preview of your very own version of the Layup List website! To make edits to the site, press `control+c` in the terminal to stop the server and change some files in the editor. Then, navigate back to the terminal and enter the command `python manage.py collectstatic && forego start` to restart the server and see the changes. Follow the steps in CONTRIBUTING.md to [add data](https://github.com/zack-overflow/layup-list/blob/gitpod/CONTRIBUTING.md#populating-initial-data) and [create a new account](https://github.com/zack-overflow/layup-list/blob/gitpod/CONTRIBUTING.md#setting-up-an-account).



## Questions?

You can learn more about Gitpod by reading [the official documentation](https://www.gitpod.io/docs/introduction). With specific questions or problems, feel free to email `zachary.s.gottesman.22 at dartmouth dot edu`