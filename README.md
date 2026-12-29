# BIP-155 AddrV2 Message Validator

Validate, encode, and decode BIP-155 addr v2 entries offline.

Validates BIP-155 addr v2 entries for all six network types (ipv4, ipv6, torv2, torv3, i2p, cjdns) with exact address lengths (4/16/10/32/32/16 bytes), encodes entries to the wire format (time, services CompactSize, network id, address, big-endian port), and decodes hex back with truncation, trailing-byte, and non-canonical CompactSize rejection.

Single-file offline Python (standard library only), with a built-in `--self-test`. No network calls.

## Sample output

```
$ python3 bip155_addrv2.py --decode 000000000101047f000001208d
{
  "time": 0,
  "services": 1,
  "network_id": 1,
  "addr": "7f000001",
  "port": 8333
}
```

## Limits

Entry validation and codec only; it does not connect to peers or process a full addr message stream.

## Get it

- **Payhip:** https://payhip.com/b/5bS8l ($8)

This repository is documentation only — it contains no source code. The tool itself is the paid download at the Payhip link above.
