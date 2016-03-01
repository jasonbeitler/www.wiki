## Homebrew backup

If you are like me and lazy, most IT people are. You want to keep a copy of your brew list. Just incase you have to reinstall or blow out brew you have the a list of all the formulas you have installed. As an added bonus I will throw in a couple handy aliases to make your life easier.

First open .profile and add the following Aliases
* `alias cleanup='brew cleanup -s --force'`
* `alias brew='brew -v'`

Next open cron 
* `crontab -e`

Paste the following
* `00 14,16,20,22 * * * /usr/local/bin/brew list > ~/Library/Mobile\Documents/com~apple~CloudDocs/BrewList.txt`

That is about it, now you have a backup of the installed formulas in Cloud Drive and a quick way to cleanup old formulas.