# Site Acronyms

[Home](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki) · [User guide](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/User-guide) · [FAQ](https://github.com/NaturalCarr/connectwise-timesheet-helper/wiki/FAQ)

In **Settings → Site Acronyms**, add an acronym, its exact CW Company, and its exact CW Site. Edit or remove rows, then **Save configuration**. No client sites are built in. Mappings stay in your browser profile and are included in exported CLI settings.

Validating work JSON can add explicit acronym/Site pairs under the configured Company. Missing names aren't guessed, conflicts stop for review, and examples don't add mappings. Matching is case-insensitive and scoped by Company; unknown acronyms use the default Site. CW populates the address after selection.

Revalidate new work after changing mappings. Saved plans keep their original Sites. JSON retains the `school` key and settings retain `schoolMappings`, so existing files and mappings keep working.
