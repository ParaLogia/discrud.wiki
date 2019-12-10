## Components
 + `Root`
   + `App`
     + (main component)

## Frontend Routes
 + `/`
   + `Splash`
 + `/login` 
   + `LoginFormContainer`
 + `/register`
   + `RegistrationFormContainer`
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
       + `UserFooter`
 + Of the remaining routes, every route except `/channels/@me` will render
    + `ChatBox`
 + This may all be subject to change