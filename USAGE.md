# Presenting the deck

The presentation source is `README.md`. Slides use Remark syntax: `---`
separates slides and `???` begins presenter notes.

Run:

```sh
make
```

Then open <http://localhost:8192/>. The local server rebuilds `index.html` and
reloads the browser when `README.md` or `index.thtml` changes. Stop the server
with Control-C.

The presentation loads Remark from a CDN, so the presenting browser needs an
Internet connection unless Remark is vendored locally first.
