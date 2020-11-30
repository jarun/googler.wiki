1. Bump `_VERSION_` in `googler`;
2. Update date and version in `googler.1`;
3. **Update [stable release URL](https://github.com/jarun/googler#downloading-a-single-file) in `README.md` (replace the version)**;
4. Update `packagecore.yaml`, if necessary;
5. Update `CHANGELOG` with the new changes;
6. Make sure [help text](https://github.com/jarun/googler#cmdline-options) in `README.md` is up-to-date;
7. Create **signed tag** and push to GitHub;
8. Create a GitHub release and populate the release notes section with what went into `CHANGELOG` earlier;
9. Notify downstream package maintainers