The SDK works as-is and does not need to bude built (on the `major-refactor` branch).

## Documentation

### Installing YUIDoc
We are using YUIDoc for the documentation of Twitch Node.js SDK. You can install YUIDoc using `npm` with this command:

```bash
$ npm install --global yuidoc
```

### Testing the docs on-the-fly
If you are going to edit the documentation, you may find it handy to run the YUIDoc server that will update automatically as you make your changes.

```bash
$ yuidoc . --server
```

You can then open the URL `http://localhost:3000` with your favourite browser to test your docs. Note that this feature of YUIDoc is intended solely for previewing your docs and you should **not** use it in production.

### Building the docs
To create the YUIDoc files, run the following command in the project's root directory:

```bash
$ yuidoc .
```

The docs will then be generated in the `docs/` directory.
