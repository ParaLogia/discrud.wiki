The following list is meant to keep track of temporary measures or skipped features that should be re-visited in later stages.

* `UserFooter` - render Settings button with dropdown instead of just a Logout button (priority: low)
* `Splash` - render ~~logo and~~ some images (priority: medium-low)
* ~~`SessionForm` - demo user login (priority: medium)~~
* Confirmation popups for deleting/leaving a server (priority: low)
* Prevention against accessing unjoined servers by entering their ids in the url (priority: medium-low) 
* ~~Animations~~ (priority: medium)
* Error rendering on server/channel forms (priority: medium-low)
* Clear out some messages from redux state to save memory (priority: low)
* ~~Allow server owners to delete all messages on their server~~
* Editing messages
* DMs
* Server/Channel name limitations

## Bugs
* Tooltips don't work well with a scroll-able server nav. I've spent 1.5 hours debugging, and it's just not working (priority: low)
* Newly joined users should also be sent across sockets (or packaged with the message response)