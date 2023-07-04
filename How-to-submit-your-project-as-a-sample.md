## Fork the samples repo

* Fork the `teams-dev-samples` [repository](https://github.com/pnp/teams-dev-samples) from GitHub and clone the forked repo into your local machine
  ```shell
   git clone <your-forked-url>
  ```

* Create a new branch from the main branch in your fork for the contribution

   ```shell
    git checkout -b mysamplebranch main
   ```

## Sample Naming and Structure

New sample submissions must follow these naming and structure guidelines:

### 1. Folder

 Go into the cloned folder

   ```shell
    cd teams-dev-samples
   ```
Each sample should be in its own folder within the /samples directory. Your folder name should include a prefix depending on the type of sample, as follows:

| Prefix | Description |
| --- | --- |
| app- | These are samples of apps that have multiple features such as a tab and a bot |
| bot- | These are simple bots, intended to show a single capability or pattern |
| msgext- | These are simple messaging extensions, intended to show a single capability or pattern |
| tabs- | These are simple tabs, intended to show a single capability or pattern |

### 2. README.md file

Your sample folder should contain a `README.md` file for your contribution. Please base your `README.md` file on one of the following templates:

| If your sample is | use this template |
| --- | --- |
| a Single Page application | [README.md](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/spa-sample/README.md) |
| a Power App | [README.md](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/powerapp-sample/README.md) |
| a SharePoint Framework solution | [README.md](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/spfx-sample/README.md) |
| a Web service based on .NET | [README.md](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/dotnet-sample/README.md) |
| a Web service based on nodeJS | [README.md](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/node-sample/README.md) |
| something else | [README.md](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/any-sample/README.md) |

Please copy the template to your project and update it accordingly. Your `README.md` must be named exactly `README.md` -- with capital letters -- as this is the information we use to make your sample public.

Each README.md file must contain detailed build and use instructions.

### 3. .gitignore

The [.gitignore](https://git-scm.com/docs/gitignore) file controls which files are ignored, to prevent checking in files that are part of packages and other files generated at build time. Since the samples run on many different platforms it is not possible to have a global .gitignore file that will work with all of them. Please include a .gitignore file in your sample folder that will ignore any packages and other files that will be created in your solution.

| If your sample is | sample gitignore |
| --- | --- |
| a Single Page application | You may find [these samples](https://github.com/github/gitignore) to be helpful |
| a Power App | usually not required |
| a SharePoint Framework solution | [.gitignore](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/spfx-sample/.gitignore) |
| a Web service based on .NET | [.gitignore](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/dotnet-sample/.gitignore) |
| a Web service based on nodeJS | [.gitignore](https://github.com/pnp/teams-dev-samples/tree/main/samples/_SAMPLE_templates/node-sample/.gitignore) |
| something else | You may find [these samples](https://github.com/github/gitignore) to be helpful |

This is also a good time to check to make sure you have removed any secrets or tenant-specific settings from your sample such as application IDs and secrets. Consider adding files that contain secrets (.env, appSettings.json, etc.) to your .gitignore, and providing sample files instead with instructions to copy and fill them in. That way you'll prevent others from accidentally checking in their secrets as well.

### 4. Screen shot

You will need to have a screenshot picture of your sample in action in the `README.md` file ("pics or it didn't happen"). The preview image must be located in the `/assets/` folder in the root of your solution. Even if it's a simple bot sending a single chat message, please include a screen shot!


### 5. Telemetry

The `README` template contains a specific tracking image at the bottom of the file with an `img` tag, where the `src` attribute points to `https://pnptelemetry.azurewebsites.net/teams-dev-samples/samples/readme-template`. This is a transparent image which is used to track viewership of individual samples in GitHub.

Update the image `src` attribute according with the repository name and folder information. For example, if your sample is named `react-todo` in the `samples` folder, you should update the `src` attribute to `https://pnptelemetry.azurewebsites.net/teams-dev-samples/samples/react-todo`

## Submit the pull request
- Commit your changes using descriptive commit message
- Create a pull request from your own fork and target the `main` branch in the [upstream repo](https://github.com/pnp/teams-dev-samples/tree/main)
- Fill up the PR template with the requested details
- Add label `teams global hack` to the PR. This will help us do some additional house keeping to your project to add a template file to make it discoverable in various websites like [adoption.microsoft.com](https://adoption.microsoft.com/sample-solution-gallery/)

Read more about the complete [contribution guidelines](https://github.com/pnp/teams-dev-samples/blob/main/CONTRIBUTING.md)
