# Bring a product into Frontitude

Every team starts from a different place, so there is no fixed procedure. Work out with the user what fits their product, and settle these points before anything is moved or pushed. The docs at https://developer.frontitude.com/ have the detail.

- **Where the copy is now.** In Figma designs, in code, or both. Designs come in through the Figma plugin, which the user runs in Figma. Copy in code comes in through the CLI ([cli.md](cli.md)) as copy components in the library.
- **One product or several.** A codebase with more than one product or app may need a CLI configuration and strings files for each, and a way to keep their copy apart in the library, such as categories or tags.
- **The strings files.** If the code already keeps its copy in strings files, check that their format is one the CLI supports (JSON, XLIFF, Android XML or Apple `.strings`; the docs have the current list). If the copy is hard-coded, moving it into strings files and wiring them into the code is a real change to the product: agree the format and the i18n library with the user, and do it in parts they can review.
- **Keys.** The workspace has a key convention (`frontitude_ping` returns it). New keys follow it, and look like the keys the code already has.
- **What is already in Frontitude.** Copy that the library already holds is reused, not pushed again (`frontitude_search_components` finds it).
- **Design context.** Copy that comes only from code has no design context, and audits need it. Plan to give it after the push, with `frontitude-design-context`.
