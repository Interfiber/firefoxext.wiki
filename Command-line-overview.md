# Command line overview

## Query extensions by name
You can query packages like so using the query command:
```bash
firefoxext query foobar
```
You might also want to page through this, so you can always pipe in into ```less``` like below
```bash
firefoxext query foobar | less
```

## Install an extension
When querying packages, the package name and id will be displayed. Copy the id of the extension you with to install and install it like below:
```bash
firefoxext install <extension id>
``` 