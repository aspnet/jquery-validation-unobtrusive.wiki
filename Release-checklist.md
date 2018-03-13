- [ ] To stage for a release, bump up the version number in the "version.props" file in the root directory, depending on the type of release (patch vs minor vs major)
- [ ] Run ".\build.cmd" on Powershell to automatically update "package.json" and create a ".nupkg" file.(see README for more info)

- [ ] **npm RELEASE:** Run "npm publish" in the root directory

- [ ] **cdnjs RELEASE:** cdnjs will pick up the new released version from npmjs in around 12 hours. https://github.com/maruilian11/cdnjs/blob/62ccaba830a4914dfa4bb4687a5fb6b6a78fa3f9/ajax/libs/jquery-validation-unobtrusive/package.json#L24 adds an npm hook that updates the cdnjs after an npm release.

- [ ] **NuGet RELEASE:** Reach out to @muratg to publish the .nupkg (created in the root directory after running ".\build.cmd") to NuGet

- [ ] **Microsoft AJAX CDN RELEASE:** Reach out to the owners of Microsoft CDN to host the scripts on it (contact @Eilon for info)