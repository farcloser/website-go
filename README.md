# go.farcloser.world

The vanity import paths of farcloser's Go modules. Each module has a page under `site/`
whose `go-import` meta tag tells `go get` which repository holds it; a browser is sent on
to the module's documentation.

`site/` is the whole site, served as it is with no build: Cloudflare Pages publishes it on
every push to `main`. The Pages project and its domain are declared in
[farcloser/infra](https://github.com/farcloser/infra).
