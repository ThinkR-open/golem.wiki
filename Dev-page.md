## Conventional commits 

Starting in August 2022, commits messages should be formatted according to [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

### Types (from https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#type)

The type should be one of

+ build: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
+ ci: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
+ docs: Documentation only changes
+ feat: A new feature
+ fix: A bug fix
+ perf: A code change that improves performance
+ refactor: A code change that neither fixes a bug nor adds a feature
+ style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
+ test: Adding missing tests or correcting existing tests

## Style

Please style the files according to `grkstyle::grk_style_transformer()`

```{r eval = FALSE}
# If you work in RStudio
options(styler.addins_style_transformer = "grkstyle::grk_style_transformer()")

# If you work in VSCode
options(languageserver.formatting_style = function(options) {
  grkstyle::grk_style_transformer()
})
```
