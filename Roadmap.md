The `couchdb` crate provides scant coverage of the CouchDB API. I intend to fix this and to provide rich coverage of the CouchDB API, but I'm first working on stabilizing the crate's API, and there's a lot of work to do here.

You can see my intentions for these upcoming API changes by looking at this [bug report](https://github.com/couchdb-rs/couchdb/labels/api%20change).

The two big changes are:

* Make the `couchdb` crate work with the `rustc-serialize` crate *and* the `serde` crate *and* alternative JSON implementations. This is necessary for applications that don't use `serde`.

* Replace all CouchDB string paths parameters with stronger types—e.g., `DatabasePath`, `DocumentPath`, `ViewPath`, etc. The goal is to make the `couchdb` crate more Rust-idiomatic and to help application programmers to catch mistakes at compile-time, not run-time.

Once the API stabilizes, I'll begin adding features to cover more of the CouchDB API.