# Bybit Quantumult X Filter

A standalone remote filter for Bybit domains.

## Import this one filter

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list`

Or use the equivalent `Bybit.conf` URL if you prefer the original filename.

## What it does

- Matches `bybit.com` and all its subdomains.
- Sends matching traffic to the Quantumult X policy named `Bybit`.
- No icon configuration is included.

The `Bybit` policy must exist in your Quantumult X configuration. Its candidate nodes should be the Taiwan nodes you want to use. A remote filter file can select a policy by name, but cannot itself create a policy group or dynamically build its candidate list from node names; that node selection belongs in `[policy]`.

## Rule format

```ini
HOST,bybit.com,Bybit
HOST-SUFFIX,bybit.com,Bybit
```
