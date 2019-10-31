Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `GuideIndex`
    * `GuideIndexItem`
  * `ArticleIndex`
    * `ArticleIndexItem`
  * `CitiesIndex`
    * `CitiesIndexItem`
  * `BreweryIndex`
    * `BreweryIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `FavoriteBreweryIndex`
    * `FavoriteBreweryIndexItem`
* `/brewery/new`
  * `BreweryForm`
* `/brewery/:breweryId`
  * `BreweryShow`
* `/brewery/:breweryId/edit`
  * `BreweryForm`