# Config Explanation
Here is a list of config items you can edit without breaking the website, it has a description as well as expected value column to show you what type of value you should fill in.

### Main Config
| Path                          | Value         | Example                                                                      | Description                                                                            |
| ----------------------------- | ------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| meta.title                    | string        | DaanGamesDG                                                                  | The title of the embed on sites such as Google or Discord                              |
| meta.page_prefix              | string        | Daan •                                                                       | The prefix of every page name displayed in the top bar                                 |
| meta.description              | string        | 16 year-old anime lover and full-stack developer from the Netherlands 🇳🇱.    | The description of the embed on sites such as Google or Discord                        |
| discord                       | string        | 304986851310043136                                                           | Your Discord userId                                                                    |
| github                        | string        | DaanGamesDG                                                                  | Your GitHub username                                                                   |
| pages.home.name               | string        | Daan                                                                         | Your name                                                                              |
| pages.home.description        | string        | 16 year-old anime lover and full-stack developer.                            | Small description about yourself                                                       |
| pages.home.buttons            | Array         | N/A                                                                          | Array of button objects                                                                |
| pages.home.buttons.icon       | string        | fa-brands fa-github                                                          | The icon id from FontAwesome (must be a free to use icon)                              |
| pages.home.buttons.path       | string        | /github                                                                      | The url the button should lead to                                                      |
| pages.home.buttons.title      | string?       | Haarlem, NL                                                                  | Not required, add a title to the button                                                |
| pages.about.about.text        | string        | Hey, my name is Daan. 16 year-old full-stack developer from the Netherlands. | A more detailed description about yourself.                                            |
| pages.about.about.picture     | string        | https://static.daangamesdg.xyz/discord/pfp.gif                               | The picture to display on the about me page                                            |
| pages.about.cards             | Array         | N/A                                                                          | Array of card objects                                                                  |
| pages.about.cards.title       | string        | Bilingual Education                                                          | The title of the card                                                                  |
| pages.about.cards.colours     | Array<string> | ["#6EE7B7", "#3B82F6", "#9333EA"]                                            | Array of colours for the border of the card                                            |
| pages.about.cards.banner      | string        | https://cdn.daangamesdg.xyz/files/niRKfMgq.png                               | Banner image to display when the modal pops up                                         |
| pages.about.cards.description | Object        | N/A                                                                          | Small description of the card itself, large description for the pop-up modal           |
| pages.about.cards.dates       | Object        | N/A                                                                          | Start date is required, enter a string date. End Date is optional, string date as well |
| pages.anime.enabled           | Boolean       | true                                                                         | If the anime section should be displayed or not                                        |
| pages.anime.mal_username      | string        | DaanGamesDG                                                                  | Your MyAnimeList.net username                                                          |
| pages.anime.text              | string        | Here is a list of anime I watched.                                           | A text to add under the anime section                                                  |
| pages.stats.chart_colours     | Array<string> | ["#6EE7B7", "#3B82F6", "#9333EA"]                                            | Array of colours to use in the chart                                                   |


### Next.js Config
| Key         | Value   | Example             | Description                                              |
| ----------- | ------- | ------------------- | -------------------------------------------------------- |
| source      | string  | /discord            | The path the redirect should listen to                   |
| destination | string  | https://google.com/ | The url the redirect should lead to                      |
| permanent   | Boolean | true                | Whether or not this redirect will always be there or not |


### Css Colours