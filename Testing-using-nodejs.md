# Testing

## Fixture

To run tests, you should create a `fixture.json` data file. You can make a copy using `fixture_example.json` file into `test/` folder. Some notes about how to fill it:

* `private site`: When you get a token for this site makes sure to pass a global scope. https://developer.wordpress.com/docs/oauth2/. It allows request information from all of your sites, for instance, in `/me/sites` endpoint.

## Running all tests

```cli
> make test-all
```

### Running specific tests

To select specific test use

```cli
> make test wpcom.site.post.comment
```