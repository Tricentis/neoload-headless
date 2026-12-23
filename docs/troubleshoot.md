# Troubleshooting

Command options are in `neoload checkvu --help`.

For verbose output, run the CLI with `--debug`:

```bash
neoload --debug checkvu --output .neoload-design/runs/<project-name>/checkvu-output <project.yaml>
```

## CheckVU and NeoLoad logs

CheckVU writes engine logs to a temporary folder and deletes that folder at the end of the run. To keep them, pass a work directory with `-w`, for example `-w .neoload-design/runs/<project-name>/checkvu-work`. CheckVU leaves that directory in place.

The CheckVU logs are in a zip under `<work-dir>/logs/checkvu/`. The NeoLoad controller log is `<work-dir>/logs/neoload.log`.

Leave the work directory unchanged. CheckVU owns its contents, including `project-input/` and `logs/`. Read the logs from there, and edit the project in your own tree.

On every run, CheckVU copies the files that the as-code project references to `<work-dir>/project-input/`. Keep the work directory outside the project directory anyway: an upload to NeoLoad Web sends the project folder, so a work directory inside it would be uploaded with the project.

## NeoLoad error codes

NeoLoad-specific error codes are documented in the [Neotys status codes](https://docs.tricentis.com/neoload-latest/en-us/content/appendices/neotys_status_codes.htm).
