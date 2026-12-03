# SHA-256 Repositories

Historically [Git used SHA-1](https://git-scm.com/docs/hash-function-transition) hash function to name content. Recently Git started supporting SHA-256 hash function which is more secure than SHA-1.

## Creating SHA-256 Repositories

To create SHA-256 repository, set `--object-format` to `sha256` during repository creation.

```txt
git init --object-format=256
```

## How to Confirm SHA-256 Repository

A SHA-256 repository uses repository format version `1`, with `extensions.objectFormat` set to `sha256`.

To check whether the repository is using sha-256 hash function, run the following commands:

```txt
$ git config core.repositoryFormatVersion
1

$ git config extensions.objectFormat
sha256
```

## GitHub Support

GitHub added a support for SHA-256 repositories (preview as of December 2026). In the new repository creation screen, in the bottom of the `Configuration` section,  there is `Choose hash algorithm` option. It is set to `SHA-1` by default. This setting can be/**should** be changed to `SHA-256`.

## Notes

- SHA-256 repositories cannot be read by older versions of Git.
- At present, there is no interoperability between SHA-256 repositories and SHA-1 repositories. For example, if the Github hosted repository uses SHA1 and local repository uses SHA-256 (or vice verse), they cannot communicate (push, pull)
