## Fork the samples repo

* Fork the `teams-dev-samples` [repository](https://github.com/pnp/teams-dev-samples) from GitHub
* Create a local git repository

    ```shell
    md teams-dev-samples
    cd teams-dev-samples
    git init
    ```

* Pull your forked copy of `teams-dev-samples` into your local repository

    ```shell
    git remote add origin https://github.com/yourgitaccount/teams-dev-samples.git
    git pull origin main
    ```

* Create a new branch from the main branch in your fork for the contribution

   ```shell
    git checkout -b mysamplebranch main
   ```
## Sample Naming and Structure

New sample submissions must follow these naming and structure guidelines:

### 1. Folder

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
| a Single Page application | [README.md](/samples/_SAMPLE_templates/spa-sample/README.md) |
| a Power App | [README.md](/samples/_SAMPLE_templates/powerapp-sample/README.md) |
| a SharePoint Framework solution | [README.md](/samples/_SAMPLE_templates/spfx-sample/README.md) |
| a Web service based on .NET | [README.md](/samples/_SAMPLE_templates/dotnet-sample/README.md) |
| a Web service based on nodeJS | [README.md](/samples/_SAMPLE_templates/node-sample/README.md) |
| something else | [README.md](/samples/_SAMPLE_templates/any-sample/README.md) |

Please copy the template to your project and update it accordingly. Your `README.md` must be named exactly `README.md` -- with capital letters -- as this is the information we use to make your sample public.

Each README.md file must contain detailed build and use instructions.

### 3. .gitignore

The [.gitignore](https://git-scm.com/docs/gitignore) file controls which files are ignored, to prevent checking in files that are part of packages and other files generated at build time. Since the samples run on many different platforms it is not possible to have a global .gitignore file that will work with all of them. Please include a .gitignore file in your sample folder that will ignore any packages and other files that will be created in your solution.

| If your sample is | sample gitignore |
| --- | --- |
| a Single Page application | You may find [these samples](https://github.com/github/gitignore) to be helpful |
| a Power App | usually not required |
| a SharePoint Framework solution | [.gitignore](/samples/_SAMPLE_templates/spfx-sample/.gitignore) |
| a Web service based on .NET | [.gitignore](/samples/_SAMPLE_templates/dotnet-sample/.gitignore) |
| a Web service based on nodeJS | [.gitignore](/samples/_SAMPLE_templates/node-sample/.gitignore) |
| something else | You may find [these samples](https://github.com/github/gitignore) to be helpful |

This is also a good time to check to make sure you have removed any secrets or tenant-specific settings from your sample such as application IDs and secrets. Consider adding files that contain secrets (.env, appSettings.json, etc.) to your .gitignore, and providing sample files instead with instructions to copy and fill them in. That way you'll prevent others from accidentally checking in their secrets as well.

### 4. Screen shot

You will need to have a screenshot picture of your sample in action in the `README.md` file ("pics or it didn't happen"). The preview image must be located in the `/assets/` folder in the root your you solution. Even if it's a simple bot sending a single chat message, please include a screen shot!

### 5. Teams manifest

Your sample should include a folder called "Manifest" containing a Teams `manifest.json` file and well-formed Teams application icons. 

 * If the manifest works as-is, you may optionally include an installable Teams application package (zip archive containing these files).
 * If the `manifest.json` requires modification before use, please do not include a zip archive. Instead, include instructions in your `README.md` file explaining how to modify the manifest and create the Teams application package

### 6. Telemetry

The `README` template contains a specific tracking image at the bottom of the file with an `img` tag, where the `src` attribute points to `https://pnptelemetry.azurewebsites.net/sp-dev-fx-webparts/samples/readme-template`. This is a transparent image which is used to track viewership of individual samples in GitHub.

Update the image `src` attribute according with the repository name and folder information. For example, if your sample is named `react-todo` in the `samples` folder, you should update the `src` attribute to `https://pnptelemetry.azurewebsites.net/sp-dev-fx-webparts/samples/react-todo`

### 7. Create app template JSON File 

Copy paste the below JSON into a file with a text editor and replace the placeholders with metadata of your app. See placeholder reference table below. Placeholders are usually enclosed in angle braces, like <prefix> or <name>. You can also add or remove data as needed, following the JSON syntax rules. 
```JSON
[
    {
        "name": "pnp-sp-dev-teams-sample-<prefix>-<name>",
        "reponame": "<prefix>-<name>",
        "source": "pnp",
        "title": "<title>",
        "shortDescription": "<short-description>",
        "url": "https://github.com/pnp/teams-dev-samples/tree/main/samples/<prefix>-<name>",
        "longDescription": [
            "<long-description>"
        ],
        "creationDateTime": "<yyyy-mm-dd>",
        "updateDateTime": "<yyyy-mm-dd>",
        "products": [
            "Teams Global Hack "
        ],
        "metadata": [
            {
                "key": "TEAMS-SAMPLE-SOURCE",
                "value": "pnp"
            },
            {
                "key": "TEAMS-SAMPLE-TYPE",
                "value": "demo"
            },
            {
                "key": "TEAMS-CLIENT-LANGUAGE",
                "value": "<client-lang>"
            },
            {
                "key": "TEAMS-CLIENT-PLATFORM",
                "value": "<client-platform>"
            },
            {
                "key": "TEAMS-CLIENT-UI",
                "value": "<client-ui>"
            },
            {
                "key": "TEAMS-SERVER-LANGUAGE",
                "value": "<server-language>"
            },
            {
                "key": "TEAMS-SERVER-PLATFORM",
                "value": "<server-platform>"
            },
            {
                "key": "TEAMS-BOT-FRAMEWORK",
                "value": "<bot-version>"
            },
            {
                "key": "TEAMS-FEATURES",
                "value": "<teams-features>"
            },
            {
                "key": "TEAMS-GENERATOR",
                "value": ""
            }
        ],
        "thumbnails": [
            {
                "type": "image",
                "order": 100,
                "url": "https://pnp.github.io/teams-dev-samples/img/thumbnails/<prefix>-<name>.png",
                "alt": "Preview of app"
            }
        ],
        "authors": [
            {
                "gitHubAccount": "<github-account-alias>",
                "company": "<company-name>",
                "pictureUrl": "<url-profile-pic>",
                "name": "<name-author>",
                "twitter": "<url-author-twitter-profile>"
            }
        ],
        "references": [
            {
                "name": "Teams developer questions",
                "url": "https://aka.ms/sample-ref-teams-dev-questions"
            },
            {
                "name": "Teams development videos from Microsoft",
                "url": "https://aka.ms/sample-ref-teams-vids-from-microsoft"
            },
            {
                "name": "Teams development videos from the community",
                "url": "https://aka.ms/sample-ref-teams-vids-from-community"
            }
        ],
        "version": "1.0.0.0"
    }
]
```





placeholder | description | example
-- | -- | --
`<prefix>` | The prefix for your app. Choose any from below-  app-, These are samples of apps that have multiple features such as a tab and a bot bot-, These are simple bots, intended to show a single capability or pattern msgext-, These are simple messaging extensions, intended to show a single capability or pattern tabs-, These are simple tabs, intended to show a single capability or pattern | app-ReporterPlus
`<name>` | Name of your app. Capitalise each word. | ReporterPlus
`<title>` | Title of your app | ReporterPlus - Teams Device Capabilities Application
`<short-description>` | Brief description of your app | The sample app demonstrates the power of integrating Teams platform with device capabilities such as camera...
`<long-description>` | Longer description of your app | Teams apps allow end users to do more by directly integrating with native device capabilities. This integration also reduces...
`<yyyy-mm-dd>` | Created date in format yyyy-mm-dd | 2021-06-24
`<client-lang>` | Client code programming language | csharp
`<client-platform>` | Client code platform | spa
`<client-ui>` | Client UI library | jquery
`<server-language>` | Server-side code programming language | csharp
`<server-platform>` | Server-side code platform | netcore
`<bot-version>` | Bot framework version | bot46
`<teams-features>` | Teams extensibility capabilities in the app like tabs, bots, message extensions etc. Comma separated. | bot, msgext
`<github-account-alias>` | Author’s github account alias |  
`<company-name>` | Company name of author |  
`<url-profile-pic>` | Url to a profile pic of the author |  
`<name-author>` | Full name of author |  
`<url-author-twitter-profile>` | Url to the twitter profile of the author |  


Save the file with a .json extension and a descriptive name.  

Validate your JSON file to make sure it is well-formed and error-free.  

Copy the json into the /assets/ folder in the root your solution before making a pull request to the samples repos. 

## Submit the pull request
- Commit your changes using descriptive commit message.
- Create a pull request from your own fork and target the `main` branch in the [upstream repo](https://github.com/pnp/teams-dev-samples/tree/main)
- Fill up the PR template with the requested details

Read more about the complete [contribution guidelines](https://github.com/pnp/teams-dev-samples/blob/main/CONTRIBUTING.md)
