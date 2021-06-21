The second update of PamplemousseCMS fixes text errors and adds language support + french langage.

**Add a language**

1. Copy and paste the lang/en.php file, rename the file with the initials of your language (example: French --> fr.php).

2. Modify the texts (what is between the quotes, not the name of the variables).

3. Edit the file includes/config.lang.php and add this below and replace "en" and "en.php" (example: "fr" and "lang/fr.php") with the initials of your language:

if($lang == "en"){
    include_once "lang/en.php";
}

4. Edit the file includes/config.php and replace "en" with the initials of your langage (exemple: $lang = "fr";).