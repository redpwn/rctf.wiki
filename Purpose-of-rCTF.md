## Design Goals

We have designed rCTF with the following attributes in mind:

* scalability
  * scoreboards should be cached using redis, and all analysis should be done on the backend
  * the UI should be as lightweight as possible while still looking decent
* simplicity
  * [installations]((https://get.rctf.redpwn.net/)) should be as easy as running a script
  * [deployments](https://github.com/redpwn/rdeploy) should be as simple as creating YAML files
  * [management](https://github.com/redpwn/rctf/blob/master/install/rctf.py) should be made trivial using a CLI tool
* customizability
  * everything about your event is configurable through a config file
  * you can access data about your CTF through the [CLI management tool](https://github.com/redpwn/rctf/blob/master/install/rctf.py).

## What's wrong with other platforms?

#### CTFd

* very low performance by default
* UI is not lightweight