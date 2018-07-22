# Welcome to Osmosis.

We provide a secure API proxy to the Bitfinex Rest API, using OAuth2 scopes to permit fine grained control over your what your applications can really do.

**_The current version of Osmosis only works with the hackathon API so should not be used for production applications_**

# Getting started

You'll need an account on the Osmosis site. Sign up here.

As part of the sign up process we will ask you for your Bitfinex API key. This key is immediately encrypted before being stored in our system.

You will then be able to create new applications using the standard OAuth2 Authorization code grant workflow using scopes to control exactly what the application is allowed to do.

Once your application is configured you can all our API, with your access key, and we will validate the request satisfies your application ruleset before sending it on to the main Bitfinex API.

## Scopes Available

Coming soon.

## End points available

Every endpoint of the Bitfinex API v2.0 is exposed via Osmosis.

# Why should you trust Osmosis?

Your API key is literally the key to the kingdom. As such the Osmosis system encrypts your keys using data that only you have. Your keys are only unlocked when you make a request through the Osmosis system.

At no point can Osmosis developers access your API keys. And in the unlikely event of a breach, the keys are worthless without your secrets to unlock them.
