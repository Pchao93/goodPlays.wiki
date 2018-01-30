## General

* `App`
  * `NavBarContainer` 
  * `SideBar`
  * `MainPage`
 
### Session Form

* `LoginFormContainer`
  * `LoginForm` 
* `SignupFormContainer`
  * `SignupForm`


### Navigation
* `NavBar`
  * `NavButtons`
  * `SessionButtonsContainer`
    * `SessionButtons`
      * state: `session`
  * `SearchBarContainer` (Bonus)
    * `SearchBar`
      * state: `gameQuery, games, session`

### Side Bar
* SideBar
  * `CollectionsListContainer`
   * state: `collections, session, ui`
    * `CollectionsList`
      * `CollectionsListItem`
  * `FriendsListContainer`
    * `FriendsList`
      * state: `users, session`
      * `FriendsListItem``
  * `FriendSearchContainer`
    * `FriendsSearch`
      * state: `friendQuery, session`

### Main Page/Search Results/Collection Display
* routes: `'directory', '/search', '/collections/id'`
* `GameListContainer`
  * state: `games`
  * state: `index header`
  * `GameList`
    * `GameListItem`
      * `CollectionButton`
        * state: `collection, played status`

### Game Show
* `Game Show Container`
  * state: `games`
  * `Game Show Page`
    * `GameListItem`
    * `CollectionButton`
      * state: `collection, played status, session`
    * `GameInformation`
    * `PurchaseLinks` (Bonus)
    * `TwitchStreams` (Bonus)
    * `GameReviewsList`
      * state: `reviews, users, session`
      * `GameReviewsItem`
      * `GameReviewForm`

