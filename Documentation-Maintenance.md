# Documentation Maintenance

The GitHub Wiki is the canonical source of detailed technical documentation. The repository README introduces the project and links to the Wiki. The Wiki repository has its own Git history, which should be maintained alongside the package history.

## Versioning and publication

The home page and sidebar identify the stable package version documented by the Wiki. Keep the published pages aligned with that version. Prepare future changes separately and review them against the matching implementation and tests.

Before a stable release:

1. Review public signatures, aliases, exceptions, configuration defaults, and mathematical guarantees against the release source.
2. Execute the documentation examples and verify the navigation and external links.
3. Update affected integration guidance and add a migration guide for breaking changes.
4. Coordinate the publication of the reviewed Markdown with the matching stable package release, updating the version in the home page and sidebar.
5. Preserve previous breaking-release migration guides and retain the Wiki's Git history as the reference for older documentation.

Keep drafts for prerelease or development behavior separate from the published stable Wiki. Record historical machine-specific benchmark measurements and implementation reports in their associated issues or pull requests rather than maintaining a permanent results page.

## Editing access

Keep the Wiki enabled and editing restricted to repository collaborators in GitHub Settings under Features. Review and version Markdown changes in the Wiki repository. [GitHub Wiki access permissions](https://docs.github.com/en/communities/documenting-your-project-with-wikis/changing-access-permissions-for-wikis)

Use stable descriptive page names, update `_Sidebar.md` when adding or moving pages, and link related topics. GitHub renders `Home.md` as the home page and `_Sidebar.md` as its custom sidebar. [GitHub Wiki sidebar documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)
