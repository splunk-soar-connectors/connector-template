# SOAR SDK App Template

This repository is a starter template for Splunk SOAR apps built with the SOAR SDK. Its app structure and metadata were generated with `soarapps init`.

## Create an app from this template

Use GitHub's **Use this template** action to create a repository. On its first push to `main`, the setup workflow updates the project and app names from the new repository name, assigns a fresh app ID, updates the development tools, and removes itself.

The generated app code is in `src/app.py`. Add app actions and asset fields there, and update `pyproject.toml` when the app needs runtime dependencies. The package entry point is `src.app:app`.

For a new SDK app outside this template, run `soarapps init` and follow its guided setup.

## Contributing

Please see the [Splunk SOAR Connectors contribution guide](https://github.com/splunk-soar-connectors/.github/blob/main/.github/CONTRIBUTING.md).

## License

This app is licensed under Apache 2.0. See [LICENSE](LICENSE).
