*### Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `Home`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/biz/:id`
  * `BusinessShow`
  * `CommentIndex`
  * `CommentForm`
* `/users/:id`
  * `ProfileComponent`
  * `CommentIndex`
* `/search`
  * `BusinessIndexOnSearch`