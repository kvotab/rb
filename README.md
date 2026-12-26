# Data Browser

Browse HDF5 (.h5), NetCDF (.nc), MATLAB (.mat, .fig), NumPy (.npy, .npz), CSV,
JSON and XML files straight in the browser: explore the tree, inspect datasets,
plot them, see figures drawn, find what differs between two files and export to
Excel. Files are read where they are, from the disk or from Google Drive;
nothing is uploaded.

**On the web:** <https://kvotab.se/rb.html>

This repository holds Data Browser on its own: the page `rb.html` and its
folder `rb/`, with the files of the site that they use, at the same paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from. Its Google Drive
button is the site's alone, since Google lets it sign in from kvotab.se only:
here its settings, in rb/js/rb-drive-config.js, are empty and the button is not
shown.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/rb.html>. [rb/README.md](rb/README.md) says
more: what is in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
