# Bybit Quantumult X Filter

## 1. Add the standalone Bybit filter

Add this remote filter URL in Quantumult X:

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list`

It routes `bybit.com` and its subdomains to the policy named `Bybit`.

## 2. Automatically collect Taiwan-named nodes

Quantumult X requires policy definitions to live in the main configuration under `[policy]`; a remote `.list` filter cannot create a policy group.

Add this one line under the existing `[policy]` section. Do not add a second `[policy]` header:

```ini
static=Bybit, server-tag-regex=台湾
```

This creates a manual-selection policy named `Bybit` and automatically includes nodes whose node names contain「台湾」. You can then manually choose one of those matched nodes. Newly added nodes with matching names are included automatically.

## Rules

```ini
HOST,bybit.com,Bybit
HOST-SUFFIX,bybit.com,Bybit
```

No icon configuration is used.
