[Video Demonstration](zoom_0.mp4)
[Diagram](pipeline.drawio.png)

Currently, our CI/CD pipeline has linting and code style enforcement, automatic unit testing, code coverage reports, and automatic JSDocs creation. These were achieved using ESLint, stylelint, prettier, Jest, and JSDocs. We plan on adding more ideas to our pipeline as we progress through the project.

Status:
For the various ideas for the CI/CD pipeline, we have made the following plans/progress:

For linting and code style enforcement, we have set up Lint Action under GitHub Actions in our pipeline. To do this, we used ESLint and Prettier for JavaScript and stylelint for CSS. Currently, whenever a commit is pushed to the repo the three linting tools will automatically evaluate the code pushed and report on it in the Actions page. The evaluation can be viewed by clicking an icon on the commit message. These linting tools basically perform style checks and enforcement on the uploaded files. You can easily see how well the committed code follows the style checks, as well as where it might be different from recommended.

For unit tests, we are using Jest, as an automation tool. We will be creating unit tests as we progress through our project, and are aiming for as high code coverage as we can manage. The tests will automatically be run upon pushing to Github, and a code coverage report will be generated.

For documentation generation, we are using JSDocs. Because of VSCode supporting JSDocs so well, we believe there will be no issues generating extensive documentation for our project very easily. In the future we may look at automatically exporting our documentation to our wiki, but for now the generated documentation will remain in the out directory of our repo.

For code quality via tool, we explored CodeClimate, but it seems to require a purchase and an organization to own the private repository, which are requirements we can’t meet at this moment. So, we decided to hold off on including this idea in our pipeline right now. We have contacted CodeClimate trying to get the service using our student status, but have yet to hear back.

For code quality via human review, we plan on using pull requests. We will require all team members to make a branch for each feature they are working on. Then, we will enforce a policy of two approving reviews required to merge any branch into main. This will include at least one review from one of the coordinators and the other review coming from a team member. We will also require all merge conflicts to be resolved before merging these pull requests into main.