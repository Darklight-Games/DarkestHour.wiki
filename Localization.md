Darkest Hour: Europe '44-'45 is localized to the following languages:

* English
* German
* Polish
* Russian
* Spanish
* Ukrainian

The game uses the language of the Steam Client to determine which localization appears. Do the following steps to change the Steam Client Language:

1. Open Steam.
2. Navigate to the `Settings` page (Steam > Settings).
3. Open the `Interface` panel.
4. Find `Steam Client Language` and select one of the support languages above.
5. Click `Restart Now` to restart Steam.

Now when you join Darkest Hour, the game will be localized into the target language!

# Submitting Translations

Translations are submitted to our online Weblate portal: https://weblate.darklightgames.com/

It is recommended that you reach out to the development team before submitting translations. Please do not submit translations unless you are a native speaker of the language.

# Syncing Translations
Syncing the translations from Weblate to the your development version of the game is easy.

## Prequisities

1. [[Development Environment Installation]]
3. virtualenv installed 
4. git installed

To sync the translations, simply run this batch file: `%RODIR%/tools/localization/sync_localization.bat`.

Note Weblate can sometimes take a while to "submit" recently made translations to the repository.

# Font Generation

Unlike modern games that have native True Type font rendering built into their engines, Unreal Engine 2 renders fonts using what are called [bitmap fonts](https://en.wikipedia.org/wiki/Computer_font#BITMAP). Therefore, this means that adding or updating fonts requires the bitmap fonts to be generated via the game's SDK using a script.

Manually creating and maintaining this script would be a laborious and painful process, which is why we have a script that will generate the fonts used by the game, and you simply need to execute the script in the SDK whenever the fonts need to be updated.

Before starting, make sure that all of the fonts in the `%RODIR%/DarkestHourDev/Fonts` folder are installed on your machine locally.

Simply follow these steps:

1. Run `%RODIR%/tools/localization/generate_fonts.bat`.
2. Copy <kbd>Ctrl+C</kbd> the `EXEC ...` command that is printed out in the command window.
3. Open the RedOrchestra SDK.
4. Click the Console button (it's near the bottom left)
5. Paste <kbd>Ctrl+V</kbd>the command you copied earlier and press <kbd>Enter</kbd>

The fonts will now be generated, though it may take a while.

## CJK Characters

Languages like Japanese, Chinese and Korean use logographic characters that represent ideas with a single character (e.g. "person" can be represented by "人"). As a result, there are tens of thousands of these characters. which means that generating a full font atlas for every possible CJK character is infeasible.

To remedy this, the font generation script will only generate the characters that are used in the translation files (in addition to the base unicode ranges defined in the `fonts.yml` file, for the language.