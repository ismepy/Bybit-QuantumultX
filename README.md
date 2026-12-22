# Bybit for Quantumult X

## Important: import the filter and add the policy separately

Quantumult X treats a remote filter subscription and a main-configuration policy as different things. Do not import a file containing a `[policy]` section as a remote filter; that causes `Invalid Line [policy]`.

### 1. Add the Bybit remote filter

Add this URL as a remote filter:

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list`

The filter matches `bybit.com` and its subdomains and routes them to the policy named `Bybit`.

### 2. Add the Bybit policy to the main configuration

In Quantumult X, edit the main configuration and add this single line under the existing `[policy]` section (do not add a second `[policy]` header if one already exists):

```ini
static=Bybit, server-tag-regex=台湾, img-url=https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/bybit.png
```

This creates a manual-selection policy named `Bybit`, dynamically matching proxy node names containing「台湾」, and sets its 108×108 PNG thumbnail.

### Files

- `Bybit.list` — remote filter subscription; add this in the Quantumult X filter/resource interface.
- `Bybit.conf` — same two filter rules in a text file; it does not contain a `[policy]` section and is not a complete Quantumult X main configuration.
- `bybit.png` — policy-group thumbnail.

Do not import the policy line as a remote filter. Add it to the main configuration under `[policy]`.
