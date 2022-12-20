Welcome to the ACShell Wiki!

## Configure  Keynote to work with ACShell

For best results the Keynotes managed with ACShell should be created with these preference settings:

**General** --> **Saving** --> **Embed copies of audio and movies in documents**: *on*

This makes sure that all audio and video files that you have aded to the presentation will be uploaded to the server as well and wont be missing on an other user's computer.

## Configure ACShell to run in editor mode

An ACShell user is a _reader_ by default. That means you can only synchronize presentations from the presentation server and view them in ACShell. The editor mode instead lets you add, edit and upload presentations from inside ACShell. If you need to be an _editor_, you will have to enter the following command in the terminal:

```sh
defaults write de.artcom.ACShell editingEnabled -bool true
```

To become a reader again:

```sh
defaults write de.artcom.ACShell editingEnabled -bool false
```

This setting will be stored in `~/Library/Preferences/de.artcom.ACShell.plist`. Just in case you need to get rid of them.

## Setup Your Presentation Server for Manual Configuration

ACShell does not have any custom server-side components. Instead it uses existing technology to do the job, namely:

* rsync to synchronize the files
* ssh to authenticate users and as rsyncs transport layer
* avahi to support automatic discovery of local libraries (optional)

To setup a server create two accounts, e.g. `pr-reader` and `pr-editor`. As the names suggest one is used for read access and the other one is used to write to library. Now create a directory owned by the `pr-editor_ user` (e.g. `/srv/keynote_library`). Make sure you have plenty of disk space, because the keynotes are usually quite big. If you don't need or want bonjour auto-discovery that's basically it.

### Configure ACShell manually

Users of the library will enter a rsync source into the **Rsync Source** text field in ACShells setup assistant. This might look like this:

`pr-reader@host.example.com:/srv/keynote_libarary`

or for write access:

`pr-editor@host.example.com:/srv/keynote_library`

During setup the users will generate SSH keys (unless they already have one) and email the public key to the administrator of the library. The library's administrator will add the key to the `~/.ssh/authorized_keys` file of either the read or the write user. That's it.

## Setup Your Presentation Server for use with Bonjour

Because dealing with the rsync sources and email addresses is cumbersome and error prone we added auto-discovery using avahi (or any other mDNS server). To set this up create a file `/etc/avahi/services/keynote_library.service`. This is a XML file containing the auto-discovery information:

```xml
<?xml version="1.0" standalone='no'?><!--*-nxml-*-->
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">
<service-group>
    <name>Our Keynote Library</name>
    <service>
        <type>_acshell._tcp</type>
        <port>22</port>
        <txt-record>administrator=admins@example.com</txt-record>
        <txt-record>readUser=pr-reader</txt-record>
        <txt-record>writeUser=pr-editor</txt-record>
        <txt-record>rsyncPath=/srv/keynote_library</txt-record>
        <txt-record>keyRequestEmailSubject=Keynote Library Subscription</txt-record>
        <txt-record>keyRequestEmailBody=Hi,
I need access to the keynote library '%n'.
Here is my public key:
        </txt-record>
    </service>
</service-group>
```

Now, send a SIGHUP to `avahi-daemon` and the library will show up in the setup assistant. The rsync source is auto-detected and the email already contains all required information except the public key.

If your server running `avahi-daemon` has multiple IP addresses or doens't host the files itself, you can add the following line containing the correct server hostname to your service definition:

```
<host-name>myserver.mydomain</host-name>
```

### Configure ACShell using Bonjour

When you start ACShell the Setup Assistant will offer installation via Bonjour. Just select the server recommended by the IT department. 

## Technical Things

### Where is all information stored?

- Presentations: `~/Library/Application Support/AC Shell/acshell_library`
- Library Settings: `~/Library/Application Support/AC Shell/settings`
- Application settings, roles, server uri: `~/Library/Preferences/de.artcom.ACShell.plist`

### How can I reset the application completely?

First quit ACShell (Cmd+Q). Then delete the following folders and files:

- `~/Library/Application Support/AC Shell`
- `~/Library/Preferences/de.artcom.ACShell.plist`

To make OS X forget all ACShell settings open the terminal and enter the following command:

```sh
defaults delete de.artcom.ACShell
```

## Known Issues

### Application stored IP address when discovered via Bonjour

Currently ACShell stores the IP address of the Presentation Server instead of the DNS name. Be aware of this when changing your IT infrastructure.