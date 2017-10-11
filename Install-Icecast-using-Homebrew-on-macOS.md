## Get Homebrew
Paste this at a Terminal prompt:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Use `brew update` to make sure to get the latest version and `brew doctor` if anything goes wrong.

More info: https://brew.sh

## Install Icecast

Run `brew install icecast` in Terminal.

## Setup Icecast server

Get a default [icecast.xml](https://dl.dropbox.com/s/nacx8ohn870ba08/icecast.xml) file.

Start by ONLY changing all the password, leave the default settings to start with.

Start the Icecast server by running `icecast -c icecast.xml` from Terminal

