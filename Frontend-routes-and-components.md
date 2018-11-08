# Frontend Routes and Components
### Root Components
Our components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer`
### Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* #### `/`
   * `HomeComponent`
   * `VideoIndex`
      * `VideoIndexItem`
* #### `/signup`
   * `SessionForm`
* #### `/login`
   * `SessionForm`
* #### `/users/:userId`
   * `UserShowComponent`
   * `ChannelIndex`
      * `ChannelIndexItem`
* #### `/channel/:channelId`
   * `ChannelShowComponent`
   * `VideoIndex`
      * `VideoIndexItem`
* #### `/videos/:videoId`
   * `VideoShowComponent`
   * `CommentIndex`
      * `CommentIndexItem`
* #### `/videos/new`
   * `VideoForm`
* #### `/videos/:videoId/edit`
   * `VideoForm`