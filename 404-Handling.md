You probably think you should respond with `404`s in one of the following ways:

- `this.throw(404)`
- `res.status = 404`

However, both are unnecessary. The easiest way is simply to `return`:

```js
app.use(function* (next) {
  var user = yield User.get(this);
  if (!user) return; // will send a `404`
  yield next; // continue downstream
})
```

This is better for multiple reasons:

1. 404s are different than other 4xx and 5xx errors (this needs a better explanation)
2. If you set `res.status` or `res.body`, then the request should be considered "handled". If you set `res.status = 404`, then you should set a `res.body` as well. Doing anything otherwise would both confuse and complicate any upstream middleware.
3. It's less work

Here's the ideal 404 handler:

```js
app.use(function *pageNotFound(next){
  yield next;
  if (this.status) return; // already handled

  // we're handling the response now, so let's set the status and body
  this.status = 404;
  var message = 'The page ' + this.path + ' was not found on this server.';
  var type = this.accepts('json', 'html');
  if (type === 'json') {
    this.body = {
      message: message
    }
  } else if (type === 'html') {
    this.type = 'html'
    this.body = '<html><body><p>' + message + '</p></body></html>'
  } else {
    this.body = message
  }
})
```