Clone the repo

```
$ git clone https://github.com/NIEM/NIEM-JSON-Spec.git
$ cd NIEM-JSON-Spec
```

Configure and build the document:

```
$ ./configure
$ make depend=build
$ make
$ make spell
```

# To publish to GitHub Pages:

If you need to update the versions to be published:
- Set variable `${pages_versions}` in `Makefile.in`.
- Re-configure the source:

   ```
   $ ./config.status
   ```

Export the document versions:
```
$ make pages
```

Edit, commit, and push the content in the mini-repo in `build/gh-pages`

In the main repo, push branch `gh-pages` to GitHub
