Please check the [issues list](/techcrunch/wp-async-task/issues) for a list of all currently known issues.

## Gotchas

#### Data race conditions

Early in the library's life, we saw data race conditions in multi-server environments such as [WordPress.com VIP](http://vip.wordpress.com/) due to the post object not propagating to the database cluster and object cache fast enough before the async task tried to retrieve a new post. This meant that when creating a post, the async task would run `get_post()` on the post ID before the post was in the database and object cache, causing our tasks to fail. We moved the trigger for the request from an immediate invocation to a `'shutdown'` invocation and haven't noticed it since then, but it may happen again, so be aware.