# Helpful Info - GitHub Action: `build`

> A GitHub Action for building instances of the [Helpful-Information App](https://github.com/rodekruis/helpful-information).

This GitHub Action should make it easier to build and prepare your instance before deploying it.
It tries to handle common build tasks and configurations automatically, reducing the need for manual setup.

## Supported version(s)

This action supports the following [versions/releases of the Helpful-Information App](https://github.com/rodekruis/helpful-information/releases):

| `helpful-information` | Node.js | GitHub Action: `build` |
| --------------------- | ------- | ---------------------- |
| `v26.12.0`            | `v24`   | `v1`                   |

## Usage

To use this GitHub Action, include it in your workflow YAML file as follows:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: 'Build HIA-instance'
        uses: helpful-info/build@v1
        with:
          includePublicFiles: true
          # ... And/or specify other options; See below.
```

### Automatic version-upgrades

When you specify the action version using `helpful-info/build@v1`, GitHub will automatically use the latest compatible release of the action (within the `v1` major version).  
This allows you to benefit from automatic updates and improvements without manually changing the version in your workflow.

Whenever there are changes to this action that will change the output significantly, or require changes to the supplied configuration/inputs, the major version will be incremented (i.e., from `v1` to `v2`) to signal potential breaking changes.

### Options

#### `publicUrl` (optional)

Specify the public URL where your instance will be deployed.  
If not provided, the action will attempt to infer it from the repository and wether GitHub Pages is being used/configured.

Always use the full URL, including `https://`.

#### Example: Use your own custom sub-domain

```yaml
- name: 'Build HIA-instance'
  uses: helpful-info/build@v1
  with:
    publicUrl: 'https://faq.example.org/'
```

**Note:** The configuration of using the custom sub-domain for GitHub Pages is out-of-scope for this action and should be handled separately, _before_ deployment.

#### Example: Use a specific sub-folder on an external host

```yaml
- name: 'Build HIA-instance'
  uses: helpful-info/build@v1
  with:
    publicUrl: 'https://example.org/projects/my-instance/'
```

**Note:** Deployment of the build-artifacts to the specified sub-folder is out-of-scope for this action and should be handled separately, _after_ the build.

#### `includePublicFiles` (optional)

Specify whether to include public files in the build output.  
Defaults to `true` if not provided; To disable, use:

```yaml
- name: 'Build HIA-instance (without public-folder)'
  uses: helpful-info/build@v1
  with:
    includePublicFiles: false
```

#### `workingDirectory` (optional)

Specify a custom directory in your repository to build the HIA-instance in. (Do _**NOT**_ end with a slash!)  
If not provided, the root of your repository will be used.

Make sure the specified directory contains [a valid `package.json`-file](https://github.com/helpful-info/template/blob/main/package.json) with a supported `helpful-information`-dependency.

```yaml
- name: 'Build HIA-instance in a specific directory'
  uses: helpful-info/build@v1
  with:
    workingDirectory: 'docs/my-hia-instance'
```

---

## Contribute

See: <https://github.com/rodekruis/helpful-information>

---

## License

Released under the Apache 2.0 License. See [LICENSE](./LICENSE).
