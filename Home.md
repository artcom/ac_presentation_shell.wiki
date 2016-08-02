Welcome to the ACShell Wiki!

## Setup your presentation server



## Configure  Keynote to work with ACShell

For best results the Keynotes managed with ACShell should be created with these preference settings:

General -> Saving -> Embed copies of audio and movies in documents: *on*

This makes sure that all audio and video files that you have aded to the presentation will be uploaded to the server as well and wont be missing on an other user's computer.

## Configure ACShell to run in editor mode

An ACShell user is a "reader" by default. That means you can only synchronize presentations from the presentation server and view them in ACShell. The editor mode instead lets you add, edit and upload presentations from inside ACShell. If you need to be an editor, you will have to enter the following command in the terminal:

```sh
$ defaults write de.artcom.ACShell editingEnabled -bool true
```

To become a reader again:

```sh
$ defaults write de.artcom.ACShell editingEnabled -bool false
```

This setting will be stored in `~/Library/Preferences/de.artcom.ACShell`. Just in case you need to get rid of them.
