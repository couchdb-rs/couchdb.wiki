The v0.3.0 release includes many breaking changes for the couchdb crate's API. The next release, v0.4.0, will include more breaking changes, though not as many as in v0.3.0. After v0.4.0, I expect to focus on covering more of the CouchDB server's API, which should entail only backwards-compatible changes.

The rationale for including more breaking changes by way of v0.4.0 has to do with overusing the new path types in the v0.3.0 release, which leads to some awkwardness in covering additional CouchDB features. Technical details are described in [issue #15](https://github.com/couchdb-rs/couchdb/issues/15).

Here are some bug reports for peeking at upcoming changes:

* [Breaking changes to the crate API](https://github.com/couchdb-rs/couchdb/labels/api%20change)
* [More coverage for the CouchDB API](https://github.com/couchdb-rs/couchdb/labels/couchdb%20api%20coverage)