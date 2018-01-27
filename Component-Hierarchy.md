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
  * `SearchBarContainer`
    * `SearchBar`
      * state: `gameQuery`

### Side Bar
* SideBar
  * `CollectionsListContainer`
   * state: `collections`
    * `CollectionsList`
      * `CollectionsListItem`
  * `FriendsListContainer`
    * `FriendsList`
      * state: `users`
      * `FriendsListItem``
  * `FriendSearchContainer`
    * `FriendsSearch`
      * state: `friendQuery`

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
      * state: `collection, played status`
    * `GameInformation`
    * `PurchaseLinks`
    * `TwitchStreams`
    * `GameReviewsList`
      * state: `reviews, users`
      * `GameReviewsItem`
      * `GameReviewForm`

