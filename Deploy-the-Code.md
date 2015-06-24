Once you have an `index.abc`

just copy it to the **htdocs** folder
```sh
$ cp index.abc deploy/htdocs
```
and commit the code


Now, on the server

update the repository
```sh
$ svn update
```
or
```sh
$ git pull
```

go to the htdocs folder and make `index.abc` executable
```sh
$ chmod +x index.abc
```