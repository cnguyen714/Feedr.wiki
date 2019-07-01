Our components are organized as follows:

* `Root`
	* `App`
		* `NavBar`
		* (main component goes here)
		* `Footer`

The following routes, defined in `App`, will render main components between `NavBar` and `Footer`:

* `/` exact, when logged out
	* `Splash` 
* `/` exact, when logged in
	* `FeedsSidebar`
		* `FeedsList`
* `/login`
	* `SessionForm`
* `/signup`
	* `SessionForm`
* `/discover`
	* `DiscoverIndex`
* `/discover/:query`
	* `SourcesByQuery`
* `/feeds/:feedId`
	* `FeedTimeline`
		* `ArticleItem`
* `/sources/:sourceId
	* `SourceTimeline`
		* `ArticleItem`
* `/article/:articleId`
	* `Article`
