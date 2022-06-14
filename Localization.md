Machinaris in v0.7+ supports internationalization (i18n) through the efforts of volunteers contributing their local translations to the application.  The following locales are currently supported, though additional translations will be needed.  Please <a href="https://github.com/guydavis/machinaris/wiki/Localization#contributing">contribute</a>!

* en: English
* fr-FR: French  -> Please help improve it!
* de-DE: German
* it-IT: Italian
* nl-NL: Dutch
* pt-PT: Portuguese

More locales are coming... please [request yours](https://github.com/guydavis/machinaris/issues). Top-priorities include:

* zh: Chinese

# Translations

Each browser request sends an 'Accept-Language' weighted list of accepted languages.  Machinaris will find the best match between the browser's requested language and the supported locales (above). The fallback default is `en` (English).  For those interested, Machinaris uses [Flask-Babel](https://pythonhosted.org/Flask-BabelEx/) for i18n.

## Contributing

First, check if your locale is listed above.  If not, let me know in via an [Issue](https://github.com/guydavis/machinaris/issues), [Discussion](https://github.com/guydavis/machinaris/discussions), or [Discord](https://discord.gg/mX4AtMTt87).  I'll generate a set of `messages.po` files for your locale, which you can then translate.  The translation files are found here:

* [Web messages](https://github.com/guydavis/machinaris/tree/develop/web/translations)
* [Landings](https://github.com/guydavis/machinaris/tree/develop/web/static/landings)
* [API messages](https://github.com/guydavis/machinaris/tree/develop/api/translations)

Following the [contribution guidelines](https://github.com/guydavis/machinaris/blob/main/.github/CONTRIBUTING.md#submitting-a-pull-request), please fork the Machinaris repository, switch to the `development` branch, then edit the `messages.po` files for your locale.

If you want to test compile your changes, please optionally follow [these steps](https://github.com/guydavis/machinaris/wiki/Contributing#updating-translations). Finally commit the updated messages.po files and send me a [Pull Request](https://github.com/guydavis/machinaris/pulls).

# Number Formats

Machinaris uses [Babel](https://babel.pocoo.org/en/latest/index.html) to support locale-dependent [number and currency formatting](https://babel.pocoo.org/en/latest/api/numbers.html).  

# Date Formats

There is only one true date format: <a href="https://www.reddit.com/r/ISO8601">ISO8601</a>.  Seriously though, this allows easy sorting in tables by date column.

<a href="https://xkcd.com/1179/">
<img src="https://imgs.xkcd.com/comics/iso_8601.png"/>
</a>