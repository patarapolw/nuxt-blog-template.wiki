This was created by

- Move personalized information from every folders to some very specific folder

```sh
/blog/**/*.md # Any deep nesting is possible
/media/
/theme.yml
```

- Separate to two repos, of theme, and of content

```sh
# Shared commands
brew install git-filter-repo # https://github.com/newren/git-filter-repo/blob/main/INSTALL.md
```

```sh
# Content repo
git remote add upstream <GIT_UPSTREAM_URL>
git fetch
git pull upstream master
git remote remove upstream
git filter-repo --path 'blog/**/*.md' --path 'media' --path theme.yml --force # and other related content folders in the past
git push origin master
```

```sh
# Theme repo
git remote add upstream <GIT_UPSTREAM_URL>
git fetch
git pull upstream master
git remote remove upstream
git filter-repo --invert-paths --path 'blog/**/*.md' --path 'media' --path theme.yml --force # and other related content folders in the past
echo '/content/' >> .gitignore
git clone <GIT_CONTENT_URL> content
git push origin master
```
