# Bybit for Quantumult X

A simple remote filter list for Bybit domains. No custom policy group, Taiwan node matching, or icon configuration is included.

## Add the remote filter

Import this URL as a remote filter:

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list`

The rules route `bybit.com` and all its subdomains to your existing `Bybit` policy. Make sure a policy named `Bybit` already exists in your Quantumult X configuration. If you want to use a different policy, replace `Bybit` at the end of both rules with that policy name.

`Bybit.conf` contains the same valid filter-list rules for compatibility; it does not contain main-configuration sections such as `[policy]`.
