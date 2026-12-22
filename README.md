# Bybit for Quantumult X

This setup routes Bybit domains through a manual-selection policy that automatically collects proxy nodes whose **node names contain「台湾」**.

## Configuration

Quantumult X keeps policy groups and remote filter lists in different sections. A remote `.list` file cannot define a policy group itself.

### 1. Add the policy to your main configuration

Under the existing `[policy]` section, add:

```ini
static=Bybit, server-tag-regex=台湾
```

This creates a manual-selection policy named `Bybit` and matches all proxy nodes whose node names contain「台湾」.

### 2. Add the remote filter

Add this URL as a remote filter:

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list`

It routes `bybit.com` and its subdomains to the `Bybit` policy.

## One-file configuration snippet

`Bybit.conf` contains both required lines, under their respective main-configuration sections. It is provided for merging into your main configuration; **do not import it as a remote filter**, because a remote filter accepts rule lines only and will reject section headers such as `[policy]`.

## Rule file

```ini
HOST,bybit.com,Bybit
HOST-SUFFIX,bybit.com,Bybit
```

No icon configuration is used.
