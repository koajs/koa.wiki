## Middleware 

Known middleware for Koa, you may want to search npm with "koa" to find more.

 - [mount](https://github.com/koajs/mount) - mount koa applications as middleware
 - [logger](https://github.com/koajs/logger) - development style logger
 - [etag](https://github.com/koajs/etag) - etag support for koa responses
 - [favicon](https://github.com/koajs/favicon) - bounce favicon requests with a 404
 - [route](https://github.com/koajs/route) - uber simple routing middleware
 - [response-time](https://github.com/koajs/response-time) - x-response-time header field middleware
 - [static](https://github.com/koajs/static) - static file serving middleware
 - [static-cache](https://github.com/jonathanong/koa-static-cache) - static file serving from memory
 - [session](https://github.com/koajs/session) - cookie-based session middleware
 - [dom](https://github.com/juliangruber/koa-dom) - server-side dom templating
 - [ratelimit](https://github.com/koajs/ratelimit) - rate limiting middleware
 - [compress](https://github.com/koajs/compress) - compression middleware
 - [router](https://github.com/alexmingoia/koa-router) - RESTful resource router
 - [method-override](https://github.com/TheHydroImpulse/koa-method-override) - HTTP method overriding middleware
 - [conditional-get](https://github.com/koajs/conditional-get) - conditional GET support
 - [rewrite](https://github.com/koajs/rewrite) - url rewriting middleware
 - [tower-router](https://github.com/tower/server-router) - Tower Router.
 - [tower-route](https://github.com/tower/server-route) - Tower Route.
 - [tower-view](https://github.com/tower/view) - DOM-based templating engine.
 - [tower-route-name](https://github.com/TheHydroImpulse/tower-route-name) - `redirectTo` middleware, along with route name translation. (Works with `tower-route`).

### Aggregates

  Aggregate modules make including common suites of middleware in your application(s) easier. This mimics the convenience of Connect's bundled middleware without forcing them on people.

  - [common](https://github.com/koajs/common) - mount, logger, response-time, static

## Context extensions

  Extensions for the `Context` prototype (`this` in middleware).

  - [basic-auth](https://github.com/koajs/basic-auth) - provides an `.auth` getter for parsing basic auth
  - [body-parser](https://github.com/koajs/body-parser) - urlencoded and JSON request body parser

## Utilities

  Misc utilities that are useful for Koa applications. Note that [co](https://github.com/visionmedia/co#yieldables) lets you `yield` a variety of types, so existing libraries using promises etc should work fine.

 - [compose](https://github.com/koajs/compose) - compose several middleware into one
 - [co libraries](https://github.com/visionmedia/co/wiki) - thunk-based libraries that work with Koa