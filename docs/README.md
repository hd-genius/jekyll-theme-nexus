# jekyll-theme-nexus
jekyll-theme-nexus is a Jekyll theme that makes it quick and easy to spin up a link tree like experience. While the theme does offer plentiful customization it prioritizes a streamlined setup that "just works" and looks nice for many different use cases.

# Usage

## Start
To use the theme just clone or create a fork of this repository. All content is generated automatically based on the _config.yml file. Editing the variables in _config.yml will allow you to control the title, preview image, tagline, links, and social links.

## Development
Instead of thinking of jekyll-theme-nexus like a gem based theme you can think of it like a template. This means that once your fork has been made you can install dependencies and continue to develop just like you would any other Jekyll site.

### Overriding styles
To edit the appearance of the theme just edit the assets/styles/theme.scss file. The styles in this stylesheet are intended for customization purposes, like fonts and colors.

While you "can" edit other files like assets/styles/styles.scss to tweak other styles its recommended to minimize changes to other files. This is because those styles are much more likely to change and they are more tightly coupled with the overall layout of the page.

The design philosophy is that the layout works "as is" and looks good enough for every use case. The aspects like colors and fonts are more personal and should be tailored to your specific aesthetic.

## Updating
It is recommended to keep your changes at the head of the git history. When pulling changes from the upstream repository it is recommended to rebase all of your changes onto the upstream changes instead of merging with them. This keeps the changes to the theme independent from your specific overrides. 
