# Bybit for Quantumult X

Bybit domain routing rules for Quantumult X.

## 1. Add the remote filter

Add this remote filter URL in Quantumult X:

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list`

Use these settings:
- Tag: `Bybit`
- Force Policy: `Bybit`
- Update interval: 86400 seconds

Or add this line under `[filter_remote]` in your main configuration:

```ini
https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list, tag=Bybit, force-policy=Bybit, update-interval=86400, opt-parser=true, enabled=true
```

## 2. Use your existing Bybit policy group

This filter routes matching domains directly to your existing `Bybit` policy group.

**Do not add another `static=Bybit` policy.** Your `Bybit` policy group is already defined in your main configuration, so creating another group with the same name is unnecessary and may cause a naming conflict.

## 3. Policy icon

Bybit's official 2026 brand announcement describes the orange “I” from its wordmark as a standalone brand mark. The included `bybit.svg` is a simplified icon based on that description, not an original SVG/PNG downloaded from Bybit's official brand-asset package.

## Included files

- `Bybit.list` — domain routing rules.
- `Bybit.conf` — ready-to-copy remote filter entry.
- `bybit.svg` — simplified policy icon based on the current orange “I” brand mark.

## Notes

- The rules match `bybit.com` and its subdomains.
- This is a domain-based routing list; it does not hard-code IP addresses.
- Other Bybit service domains outside `bybit.com`, if needed, should be added only after verification.
