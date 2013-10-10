## Middleware 

Known middleware for Koa, you may want to search npm with "koa" to find more.

 - [koa-mount](https://github.com/koajs/mount) - mount koa applications as middleware
 - [koa-logger](https://github.com/koajs/logger) - development style logger
 - [koa-etag](https://github.com/koajs/etag) - etag support for koa responses
 - [koa-favicon](https://github.com/koajs/favicon) - bounce favicon requests with a 404
 - [koa-response-time](https://github.com/koajs/response-time) - x-response-time header field middleware
 - [koa-static](https://github.com/koajs/static) - static file serving middleware
 - [koa-static-cache](https://github.com/jonathanong/koa-static-cache) - static file serving from memory
 - [koa-dom](https://github.com/juliangruber/koa-dom) - server-side dom templating
 - [koa-compress](https://github.com/koajs/compress) - compression middleware
 - [koa-router](https://github.com/alexmingoia/koa-router) - RESTful resource router
 - [koa-method-override](https://github.com/TheHydroImpulse/koa-method-override) - HTTP method overriding middleware
 - [koa-conditional-get](https://github.com/koajs/conditional-get) - conditional GET support
 - [koa-rewrite](https://github.com/koajs/rewrite) - url rewriting middleware
 - [tower-router](https://github.com/tower/server-router) - Tower Router.
 - [tower-route](https://github.com/tower/server-route) - Tower Route.
 - [tower-view](https://github.com/tower/view) - DOM-based templating engine.
 - [tower-route-name](https://github.com/TheHydroImpulse/tower-route-name) - `redirectTo` middleware, along with route name translation. (Works with `tower-route`).

### Aggregates

  Aggregate modules make including common suites of middleware in your application(s) easier. This mimics the convenience of Connect's bundled middleware without forcing them on people.

  - [koa-common](https://github.com/koajs/common) - mount, logger, response-time, static

## Context extensions

  Extensions for the `Context` prototype (`this` in middleware).

  - [basic-auth](https://github.com/koajs/basic-auth) - provides an `.auth` getter for parsing basic auth
  - [koa-body-parser](https://github.com/jonathanong/koa-body-parser) - urlencoded and JSON request body parser
  - [koa-writable-context](https://github.com/jonathanong/koa-writable-context) - use `this` as a writable stream
  - [koa-buffer-stream](https://github.com/jonathanong/koa-buffer-stream) - buffer a response stream into a single buffer
  - [koa-decode-request](https://github.com/jonathanong/koa-decode-request) - decode a request stream's content encoding
  - [koa-save-to-file](https://github.com/jonathanong/koa-save-to-file) - save a stream (such as the request) to a file
  - [koa-context-tick](https://github.com/jonathanong/koa-context-tick) - use nextTick, setImmediate, setTimeout, and setInterval with generators

## Utilities

  Misc utilities that are useful for Koa applications. Note that [co](https://github.com/visionmedia/co#yieldables) lets you `yield` a variety of types, so existing libraries using promises etc should work fine.

 - [compose](https://github.com/koajs/compose) - compose several middleware into one
 - [co libraries](https://github.com/visionmedia/co#associated-libraries) - thunk-based libraries that work with Koa