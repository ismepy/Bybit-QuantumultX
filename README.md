# Bybit for Quantumult X

A simple remote filter list for Bybit domains and related service domains. No custom policy group, Taiwan node matching, or icon configuration is included.

## Add the remote filter

Import this URL as a remote filter:

`https://raw.githubusercontent.com/ismepy/Bybit-QuantumultX/main/Bybit.list`

The rules route the listed Bybit domains and service domains to your existing `Bybit` policy. Make sure a policy named `Bybit` already exists in your Quantumult X configuration.

The domain list is based on the community-maintained V2Fly domain-list-community Bybit dataset. It includes two telemetry-related domains as well as two exact host entries. It is not an official domain list published by Bybit.

`Bybit.conf` contains the same valid filter-list rules for compatibility; it does not contain main-configuration sections such as `[policy]`.
