# Branches

[Develop](https://github.com/thinkshout/thinkshout/tree/develop) is where new features should be merged. `stage` is used for content staging. New features should not be merged here until they are fully ready to go live. New features merged into `stage` may unintentionally be launched before they are ready when content changes go live.

# Publishing

Netlify handles all publishing. `stage` is mapped to https://stage.thinkshout.com and `live` is mapped to https://thinkshout.com.

Netlify will build preview environments for all branches and commits. Branch previews are generally available at https://BRANCH--thinkshout.netlify.com. Pull Request preview urls are published to the PR in the Checks section.