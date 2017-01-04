# Branches

[Develop](https://github.com/thinkshout/thinkshout/tree/develop) is where new features should be merged. Master is used for content staging. New features should not be merged here until they are fully ready to go live. New features merged into master may unintentionally be launched before they are ready when content changes go live.

# Publishing to staging

If you need to test new features on [staging](stage.thinkshout.com) run `rake stage`. You'll need AWS keys set as environment variables. This will bypass the automated Travis deployment and go directly to AWS. 

# Publishing to production
Once features are ready to be go live merge to master. Let the automated deployment run. Test on Staging again. Then merge to [live](https://github.com/thinkshout/thinkshout/tree/live). You can also bypass the repository and Travis by running `rake publish`, but this is rarely needed. 