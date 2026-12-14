# Plant lookup API

A small Node.js and Express example that searches an in-memory list of plants. [server.js](server.js) matches a condition string and returns the first matching entry as JSON. The records are sample data and must not be used for healthcare decisions.

## Start the API

The tracked package manifest is for Create React App, but this checkout has no React source tree. To run the standalone server without changing the manifest or lockfile, install its two direct dependencies in a temporary directory.

```bash
deps="$(mktemp -d)"
npm install --prefix "$deps" express body-parser
NODE_PATH="$deps/node_modules" node server.js
```

Run these commands from the repository root in a POSIX shell with Node.js and npm installed. The server listens on port 3000. Stop it with Ctrl+C.

## Check the route

In a second terminal, exercise the no-match case.

```bash
curl -i http://localhost:3000/recommend \
  -H 'Content-Type: application/json' \
  -d '{"condition":"example-unmatched"}'
```

| Request | Result |
| --- | --- |
| Exact match, ignoring case | JSON containing `plant`, `origin`, `tree_type` and `recommendation` |
| Unknown string | HTTP 404 |

This is a fixed lookup table with no conversational model or database. The handler assumes a string input. Next steps include validating request bodies, declaring the server dependencies directly and adding route tests.
