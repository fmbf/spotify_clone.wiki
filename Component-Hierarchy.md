# Component Hierarchy
---
+ Root
  + App
    + MainComponent
      + Browse
        + BrowseIndex
          + BrowseIndexItemContainer
      + Profile
        + ProfileInfoContainer
        + SongIndex
          + SongIndexItemContainer
            + SongIndexItemSubMenuContainer (bonus)
    + LeftSidebarComponent
      + SidebarIndex
        + SidebarIndexItem
    + PlaybackComponent
      + LeftPlaybackComponentContainer
      + MainPlaybackComponentContainer
      + RightPlaybackComponentContainer
    + PlaylistFormContainer
      
---



# Main

## Browse
(Reusable for Playlists, Artists, Albums, Users)

  * `BrowseIndex`
    * `BrowseIndexItemContainer` + `BrowseIndexItem`

## Profile
(Reusable for Playlists, Artists, Albums, Users)

  * `ProfileInfoContainer` + `ProfileInfo`
  * `SongIndex`
    * `SongIndexItemContainer` + `SongIndexItem`
      * *(Bonus) :*
      * `SongIndexItemSubMenuContainer` + `SongIndexItemSubMenu` (share, add to playlist, etc)
        * `SongIndexItemSubMenuItem`
  * *(Bonus) :*
  * `BrowseIndex` (reuse as 'Related Artists, Playlists, Albums, etc')
    * `BrowseIndexItemContainer` + `BrowseIndexItem`
---
## LeftSidebarComponent
+ `SidebarIndex`
  + `SidebarIndexItemContainer` + `SidebarIndexItem`
---