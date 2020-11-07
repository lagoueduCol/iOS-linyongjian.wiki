1. Install Homebrew - https://brew.sh/

```shell
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

2. Install oh-my-zsh (optional) - https://ohmyz.sh/
```shell
$ sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

3. Install zsh git (optional) - https://github.com/ohmyzsh/ohmyzsh/blob/master/plugins/git/git.plugin.zsh
```shell
$ brew install zsh-git-prompt
```

4. Install rbenv - https://github.com/rbenv/rbenv
```shell
$ brew install rbenv ruby-build rbenv-vars
```

5. Install the latest version of Ruby
```shell
$ rbenv install --list
$ rbenv install 2.7.1
$ rbenv local 2.7.1
```

6. Install bundler - https://bundler.io
```shell
$ gem install bundler
```

7. Init bundler 
```shell
$ bundle init
```

8. Install Cocoapods - https://cocoapods.org/
9. Install fastlane - https://fastlane.tools/
Check the versions https://rubygems.org/search?utf8=%E2%9C%93&query=cocoapods and update the `Gemfile`
```
# frozen_string_literal: true

source "https://rubygems.org"

git_source(:github) {|repo_name| "https://github.com/#{repo_name}" }

gem "cocoapods", "1.10.0" # Please check the version in the Gemfile in this repo
gem "fastlane", "2.166.0" 
```

```shell
$ bundle install
```

10. Check the local gem versions
```shell
bundle exec gem list
```