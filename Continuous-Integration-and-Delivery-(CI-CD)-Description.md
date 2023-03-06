Since all work for the group was being done using GitHub, such as pull requests and issue tracking, GitHub Actions seemed like the best choice for the CI/CD aspect of our application. The tool offers an intuitive and seamless integration with GitHub, allowing us to easily automate our workflows. Especially since our app is a React Node.js application, GitHub Actions offers a few different templates to get started in terms of building and testing the tool.

Both files for CI and CD are YAML files and they describe what and when each should run. The files can be found under the `.github/workflows` folder in the repo.

## Continuous Integration

For Continuous Integration, the file `ci.yml` takes care of it.

On the top of the file we set the workflow to be triggered by either a push or a pull request made to the main branch of the repository. This is to ensure that the new work being done is being tested and integrated with the full codebase at any point of contact with it. By making it run at pull requests, we can make sure the features are not breaking anything else from other parts of the code.

In the file, we define a single job named build, which runs on Ubuntu. We also create a matrix strategy in order to try out the code in three separate environments, each with a different version of Node.js - 14, 16, and 18. This ensures the code is being built and tested in multiple environments.

The job includes several steps that get executed each time the actions runs, which include: checking out the repository code, setting up the specified version of Node.js, installing the node dependencies using "npm ci", building the source code using "npm run build", and running tests using "npm test".

## Continuous Delivery

For Continuous Delivery, the file `cd.yml` takes care of it. For now, since we are only working with a static website as an minimum viable product, we thought of the idea of deploying it to GitHub Pages, a hosting tool for static websites directly through GitHub - and completely free for public repositories!

Similarly to the CI file, we also set up a trigger on push to main. However, we also have a trigger named `workflow_dispatch` which allows us to trigger the action manually from GitHub if needed.

We set permissions for contents to write so that the GitHub Actions bot has write access to the repo and can actually modify the `gh-pages` branch in order to deploy the static application.

Finally, we run the job. This time we only use a single version of Node (16) since we don't want to deploy the page multiple times. It then uses the `peaceiris/actions-gh-pages` in order to deploy the build folder to the proper branch.