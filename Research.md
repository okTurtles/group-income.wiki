## Elm

Related to [#99](https://github.com/okTurtles/group-income-simple/issues/99).

- [Introducing Elm to a JS Web App](http://tech.noredink.com/post/126978281075/walkthrough-introducing-elm-to-a-js-web-app)
- [Building a Live-Validated Signup Form in Elm](http://tech.noredink.com/post/129641182738/building-a-live-validated-signup-form-in-elm)
- [Farewell to FRP](http://elm-lang.org/blog/farewell-to-frp)

Also:

- See Concurrency in [Advanced Topics](http://elm-lang.org/docs/advanced-topics)
- [JavaScript Iterop](http://guide.elm-lang.org/interop/javascript.html)
- [JSON](https://www.reddit.com/r/elm/comments/4nsany/stupid_question_why_is_it_not_possible_to/), [JSON](http://folkertdev.nl/blog/elm-messy-json-value)
- [Child/parent component comms](http://folkertdev.nl/blog/elm-child-parent-communication)
- [HTML/templates/vue](https://www.reddit.com/r/elm/comments/4oag03/question_making_elm_friendly_for_designers_ala/)
- [brain hack](https://www.reddit.com/r/elm/comments/4ngy4s/small_brain_hack_to_help_grok_elm_syntax/)
- [ADTs](http://blog.jenkster.com/2016/06/functional-mumbo-jumbo-adts.html)
- https://www.reddit.com/r/elm/comments/4o79vj/what_does_the_syntax_mean_in_an_update_function/

## Review Twitter's switch back to server-side architecture

https://news.ycombinator.com/item?id=4040929

## Service Workers?

Useful for offline web apps.

From: https://github.com/slightlyoff/ServiceWorker/blob/master/explainer.md

> We can use service workers:
> 
> * To make sites work [faster and/or offline](https://www.youtube.com/watch?v=px-J9Ghvcx4) using network intercepting
> * As a basis for other ‘background’ features such as [push messaging](http://updates.html5rocks.com/2015/03/push-notificatons-on-the-open-web) and [background synchronization](https://github.com/slightlyoff/BackgroundSync/blob/master/explainer.md)

From: https://jakearchibald.com/2014/using-serviceworker-today/

> ServiceWorker is a background worker, it gives us a JavaScript context to add features such as push messaging, background sync, geofencing and network control.
> 
> In terms of network control, it acts like a proxy server sitting on the client, you get to decide what to do on a request-by-request basis. You can use this to make stuff work faster, offline, or build new features.

And:

> With the ServiceWorker, we get to first-render over a second faster, and our first render includes images, which takes 16 seconds without ServiceWorker. They're cached images of course, but ServiceWorker allows us to present a fully-rendered view while we go to the network for latest content.

## Documentation?

If our documentation for devs starts getting unwieldy, take a look at some of the doc gen stuff out there:

- Gitbook: http://vuex.vuejs.org/en/intro.html
- Read the Docs: http://solidity.readthedocs.io/en/latest/
- TrustOSS: https://github.com/trustoss