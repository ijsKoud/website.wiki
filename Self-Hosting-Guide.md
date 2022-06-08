# Self-hosting
Hey 👋, If you are looking to self-host this website than make sure to follow this guide!
The guide should be easy to follow, however we do expect you to have some basic knowledge when it comes to using GitHub, editing and uploading files.

*Note: before continuing make sure you read and follow the [Terms of Use](/DaanGamesDG/website#terms-of-use)!*

### Step 1:
Make sure to fork this repo, you will need to make some changes to the config files before you can host it yourself.
To fork it, press the "Fork" button in the top right corner of your screen. After that give the repo a name and press fork.

![Fork Button Location](https://cdn.discordapp.com/attachments/711957715668434975/984192660556378122/unknown.png)

### Step 2:
After you forked this repo, you will need to edit the config file. There are a lot of options you can change, you can for example turn off the anime part on the about me page. To edit the config either via the browser or by cloning the repo on your machine, editing the files and pushing commits from there (recommended).

There are 3 files you can edit (a lot more but those 3 files contain the settings):
| Name | Location | Description |
|----------|:-------------:|------:|
| Main Config | [/config.json](/DaanGamesDG/website/tree/main/config.json) | The main config containing all of the websites customisable settings |
| Next.js Config | [/next.config.js](/DaanGamesDG/website/tree/main//next.config.js) | A config file mainly used for redirect links |
| Css Colors | [/styles/index.scss](/DaanGamesDG/website/tree/main/styles/index.scss) | A file with a lot of color $ variables used for different items |

If you want to know what setting means what, please [click here](config-explanation)

### Step 3:
Step 3 is optional but recommended, this is where you change the websites logo. First, get/create a logo and make sure it is a clear image. After that head over to [favicon generator](https://realfavicongenerator.net/). Upload your logo and generate the favicon files. After that, replace them with the ones in [/DaanGamesDG/website/public/favicons/](/DaanGamesDG/website/tree/main/public/favicons). Make sure to also copy the **favicon.ico** file to the [/DaanGamesDG/website/public/](/DaanGamesDG/website/tree/main/public/) directory.

### Step 4:
Hosting your website...
WakaTime Api explanation