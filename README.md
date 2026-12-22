# Bybit for Quantumult X

Bybit domain routing rules for Quantumult X.

## What this configuration does

- Creates a manual-selection policy group named `Bybit`.
- Automatically includes all proxy nodes whose **node names contain「台湾」**.
- Lets you manually choose a Taiwan node inside the `Bybit` group.
- Routes `bybit.com` and its subdomains through the selected node.

## Import

Import this configuration file:

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.conf`

The configuration contains both the `[policy]` group and the `[filter_remote]` rule subscription.

## Policy matching

The policy is defined as:

```ini
static=Bybit, server-tag-regex=台湾, img-url=https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/bybit.svg
```

`server-tag-regex=台湾` matches node names containing the text「台湾」. It does not match a policy group named「台湾」. Newly added nodes with matching names can be included automatically.

## Included files

- `Bybit.conf` — policy group and remote filter configuration.
- `Bybit.list` — Bybit domain routing rules.
- `bybit.svg` — current repository icon asset.

## Notes

- The node filter is based on node names, not subscription/resource names.
- Local nodes defined under `[server_local]` may not be matched by `server-tag-regex`.
- If no node name contains「台湾」, the policy group may have no usable candidates.
