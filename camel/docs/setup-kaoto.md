# Set up Kaoto (visual route designer)

Kaoto is an open-source visual designer for Camel routes. It edits the same `*.camel.yaml` files this repository uses, so you can switch between the diagram and the YAML at any time.

## Install

| Step | Action |
| --- | --- |
| 1 | Install [VS Code](https://code.visualstudio.com/) |
| 2 | Install the extension: `code --install-extension redhat.vscode-kaoto` |
| 3 | Make sure Camel JBang works (`camel --version`); Kaoto uses it to run routes |

**Verify:** `code --list-extensions` lists `redhat.vscode-kaoto`, and opening any `*.camel.yaml` file offers the Kaoto designer.

## Workflow used in this repository

1. Create or open a `*.camel.yaml` file in VS Code.
2. Design the route visually in Kaoto, or type the YAML directly.
3. Review the YAML diff before committing; the YAML file is the source of truth.
4. Run it from a terminal with `camel run …`.

## Tips

- Keep property placeholders (`{{key}}`) in the route and their values in `application.properties`.
- Give every route an `id`; Kaoto, logs and `camel get route` all show it.
