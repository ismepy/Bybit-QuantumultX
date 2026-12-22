# Bybit for Quantumult X

Bybit domain routing rules for Quantumult X.

## 1. Add the remote filter

In Quantumult X, open **配置文件 → 资源解析器/远程资源** (menu wording may vary) and add this remote filter URL:

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list`

Suggested filter settings:
- Tag: `Bybit`
- Force Policy: `Bybit`
- Update interval: 86400 seconds

Alternatively, add this line under `[filter_remote]` in your main configuration:

```ini
https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list, tag=Bybit, force-policy=Bybit, update-interval=86400, opt-parser=true, enabled=true
```

## 2. Add the Bybit policy group and icon

A remote filter can route matching domains to a policy, but the policy group itself must exist in your main configuration. Add the following under `[policy]`:

```ini
static=Bybit, YOUR_EXISTING_PROXY_GROUP, img-url=https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/bybit.svg
```

Replace `YOUR_EXISTING_PROXY_GROUP` with the exact name of a proxy policy/group already defined in your configuration. The Bybit group will use that group as its selectable default member.

## 3. Included files

- `Bybit.list` — domain routing rules.
- `Bybit.conf` — copy-ready configuration snippets.
- `bybit.svg` — Bybit-themed policy icon.

## Notes

- The rules match the apex domain `bybit.com` and its subdomains.
- This is a domain-based routing list; it does not hard-code IP addresses.
- If Bybit adds service domains outside `bybit.com`, they may need to be added after verification.
- After importing, confirm that the policy group name in the remote filter is exactly `Bybit`.
