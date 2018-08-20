# FAQ

We try to document as many of our decisions, still, you might have some questions, which is what we try to answer here.

## Why are you not "just" using X

As in most software projects, many of the decisions were made over time, but we are of course also open for improvements. Instead of just start to spend a lot of time on it, we recommend to reach out on #javascript in Drupal slack and maybe even pick a ["good first issue"](TODO).

## Why are you using react?

[Drupal JavaScript Initiative: The Road to a Modern Administration UI](https://www.lullabot.com/articles/drupal-javascript-initiative-the-road-to-a-modern-administration-ui)

## Why are you using Redux instead of just simple react

Complex interfaces have a lot of state, for example coming from external data stored in Drupal. We've all had good experiences with [Redux](https://redux.js.org/) in the past, so we went with that.

## Why are you not embedding React into Drupal

We are convinced that by building a completely javascript interface we will be able to build an overall better user experience. The [blog post](https://www.lullabot.com/articles/drupal-javascript-initiative-the-road-to-a-modern-administration-ui) gives some more details.

## Why is there no serverside rendering?

We started discussing that in [#185](https://github.com/jsdrupal/drupal-admin-ui/issues/185), but it is tricky, as we don't necessarily have javascript available on the server. On top of that our goal is to build a great user experience, and well, serverside rendering distracts from this goal for now.

## Other question?

Don't hesitate to jump into #javascript and start engaging :) We have a [welcoming environment](https://github.com/jsdrupal/drupal-admin-ui/blob/master/CODE_OF_CONDUCT.md).