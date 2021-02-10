[Video Demonstration](zoom_1.mp4)
[Diagram](pipeline.drawio.png)

Currently, our CI/CD pipeline only has linting and code style enforcement. These were achieved using ESLint, stylelint, and prettier. We plan on adding more ideas to our pipeline as we progress through the project.

Status:
For the various ideas for the CI/CD pipeline, we have made the following plans/progress:

For linting and code style enforcement, we have set up Lint Action under GitHub Actions in our pipeline. To do this, we used ESLint and Prettier for JavaScript and stylelint for CSS. Currently, whenever a commit is pushed to the repo the three linting tools will automatically evaluate the code pushed and report on it in the Actions page. The evaluation can be viewed by clicking an icon on the commit message. These linting tools basically perform style checks and enforcement on the uploaded files. You can easily see how well the committed code follows the style checks, as well as where it might be different from recommended.

For unit tests, we plan to use Jest, as an automation tool. We decided to not include this yet, because we haven’t started working on the actual web app yet, and we don’t want to force our team to learn a new tool while also working on the pp.

For documentation generation, we plan to use JSDocs, but we have not included it in our pipeline yet, because of the same reason that we stated above for unit tests. We don’t want to overwhelm our team, so we will add this to our pipeline as we progress through the project.

For code quality via tool, we explored CodeClimate, but it seems to require a purchase and an organization to own the private repository, which are requirements we can’t meet at this moment. So, we decided to hold off on including this idea in our pipeline right now. We will look into contacting CodeClimate and Codacy and trying to get the service using our student status or using the free trial and rotating the account holder, since this project ends in 5 weeks.

For code quality via human review, we plan on using pull requests. We will require all team members to make a branch for each feature they are working on. Then, we will enforce a policy of two approving reviews required to merge any branch into main. This will include at least one review from one of the coordinators and the other review coming from a team member. We will also require all merge conflicts to be resolved before merging these pull requests into main.