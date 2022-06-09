# Self-hosting
Hey 👋, If you are looking to self-host this website than make sure to follow this guide!
The guide should be easy to follow, however we do expect you to have some basic knowledge when it comes to using GitHub, editing and uploading files.

*Note: before continuing make sure you read and follow the [Terms of Use](/DaanGamesDG/website#terms-of-use)!*

### Step 1: Forking the repository
Make sure to fork this repo, you will need to make some changes to the config files before you can host it yourself.
To fork it, press the "Fork" button in the top right corner of your screen. After that give the repo a name and press fork.

![Fork Button Location](https://cdn.discordapp.com/attachments/711957715668434975/984192660556378122/unknown.png)

### Step 2: Editing the config files
After you forked this repo, you will need to edit the config file. There are a lot of options you can change, you can for example turn off the anime part on the about me page. To edit the config either via the browser or by cloning the repo on your machine, editing the files and pushing commits from there (recommended).

There are 3 files you can edit (a lot more but those 3 files contain the settings):
| Name | Location | Description |
|----------|:-------------:|------:|
| Main Config | [/config.json](/DaanGamesDG/website/tree/main/config.json) | The main config containing all of the websites customisable settings |
| Next.js Config | [/next.config.js](/DaanGamesDG/website/tree/main/next.config.js) | A config file mainly used for redirect links |
| Css Colours | [/styles/index.scss](/DaanGamesDG/website/tree/main/styles/index.scss) | A file with a lot of colour $ variables used for different items |

If you want to know what setting means what, please [click here](Config-Explanation)

### Step 3: Changing the website logo
Step 3 is optional but recommended, this is where you change the websites logo. First, get/create a logo and make sure it is a clear image. After that head over to [favicon generator](https://realfavicongenerator.net/). Upload your logo and generate the favicon files. After that, replace them with the ones in [/DaanGamesDG/website/public/favicons/](/DaanGamesDG/website/tree/main/public/favicons). Make sure to also copy the **favicon.ico** file to the [/DaanGamesDG/website/public/](/DaanGamesDG/website/tree/main/public/) directory.

### Step 4: Setting up WakaTime
The stats page shows coding stats using [WakaTime](https://wakatime.com/). What you need to do is create an account if you haven't already, download and install the plugin for the editor you are using and get the API Key. You will need this in the next step.

### Step 5: Hosting your website on Vercel
We are going to host this project using [Vercel](https://vercel.com/), you can host it yourself on a VPS or local computer too however I recommend using Vercel because it is both free and it will automatically update the website when a new commit is pushed to the repo.

First create an account if you haven't already, it is recommended to do that via GitHub because you will need to connect it in the end anyway.
After that click on the "New Project" button.

![New Project Button](https://cdn.discordapp.com/attachments/711957715668434975/984347938627149844/unknown.png)

Once there, select the forked repository and click on "Import". After that, click on the "Environment Variables" dropdown menu.

![Environment Variable Dropdown](https://cdn.discordapp.com/attachments/711957715668434975/984348443025748038/unknown.png)

Add the following value to it. Don't forget that you should replace the "YOUR_API_KEY_HERE" with the copied WakaTime Api key from the last step.

![Environment Variable Value](https://cdn.discordapp.com/attachments/711957715668434975/984348703814987786/unknown.png)

After that press "Deploy" and your website is ready to go!

### Step 6: Assigning a Domain
If you have a custom domain you want to use rather than using the Vercel provided domain, you can follow this step to add it to your project. The first thing to do is to go the settings.

![Settings](https://cdn.discordapp.com/attachments/711957715668434975/984349702420062218/unknown.png)

After that click on "Domains", fill in your domain and press on the "Add" button.

![Domain Settings](https://cdn.discordapp.com/attachments/711957715668434975/984350050887020625/unknown.png)

You might see an error about an incorrectly configured domain, this is because your domain isn't pointed to Vercels DNS servers (76.76.21.21 or cname.vercel-dns.com). Make sure to update your DNS config with the correct values, the pop-up will tell you how to do this.