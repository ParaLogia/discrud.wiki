## Components
 + `Root`
   + `App`
     + (main component)

## Frontend Routes
 + `/`
   + `Splash`
 + `/login` 
   + `Login`
 + `/register`
   + `Register`
 + `/channels/@me`
   + `DMIndex`
 + `/channels/@me/:dmId`
   + `DMShow`
 + `/channels/:serverId/:channelId`
   + `ChannelShow`

## Notes
 + The following will be rendered for every route except `/`, `/login`, and `/register`
     + `Header`
     + `Sidebar`
       + `ServerIndex`
       + `ChannelIndex`
 + Of the remaining routes, every route except `/channels/@me` will render
    + `ChatBox`
 + This may all be subject to change