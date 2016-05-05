Debby can check multiple package managers.
Normally this works out-of-the-box.
In [some cases](https://github.com/lode/debby/blob/master/README.md#faq) you'll need to tell Debby where to find which manager.

- [Composer](#composer)
- [npm](#npm)

---

## Composer

Tell Debby where to find the `composer.json`/`lock` files.

``` json
{
	"check_composer": {
		"path": "/path/to/composerjson/"
	}
}
```

## npm

Tell Debby where to find the `package.json` file.

``` json
{
	"check_npm": {
		"path": "/path/to/packagejson/"
	}
}
```
