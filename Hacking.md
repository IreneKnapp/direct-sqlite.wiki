# Pull request guidelines

* TODO what is expected from PRs to get them merged

# Testing

Running tests:

```
cabal sandbox init
cabal install --enable-tests --only-dep
cabal test
```

# Release checklist

1. Test `master locally`
2. Check that Travis CI build passes on the HEAD revision.
3. Update changelog.
4. Bump versions in the .cabal file.
5. Build an sdist.  Test the sdist in a separate sandbox.
6. Upload to Hackage
7. Tag the current HEAD with `vX.Y.Z` version (`git tag -a vX.Y.Z`, `git push --tags`)

# Upgrading sqlite3

When accepting pull requests for upgrading the bundled sqlite3 cbits, make sure the Mac OS X build fix has been applied.  See https://github.com/IreneKnapp/direct-sqlite/pull/47 for details.
