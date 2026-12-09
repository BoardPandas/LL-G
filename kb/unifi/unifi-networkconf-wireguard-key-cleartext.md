---
tech: unifi
tags: [unifi, vpn, wireguard, secrets, controller-api]
severity: high
---
# UniFi classic REST networkconf endpoint returns the WireGuard server private key in cleartext

## PROBLEM

Calling the UniFi classic controller REST endpoint
`network/api/s/default/rest/networkconf` to inspect site-to-site VPN
configuration returns the WireGuard server's **private key in cleartext**
inside the response, even when only peer/public info was needed (listing
peers, checking tunnel status, confirming a subnet). It is easy to log or
paste this response into a ticket or chat without realizing a secret key
material is in it.

## WRONG

```http
GET /api/s/default/rest/networkconf
# Logged/pasted in full for troubleshooting -- the response includes
# wireguard_private_key in cleartext for any site-to-site VPN network.
```

## RIGHT

```python
# Filter the sensitive field out before logging, displaying, or pasting the
# response anywhere, or use the integration API if peer/public info is all
# that's needed.
resp = get("/api/s/default/rest/networkconf")
for net in resp["data"]:
    net.pop("wireguard_private_key", None)
    net.pop("x_wireguard_private_key", None)  # some firmware versions use this key name
log(resp)
```

## NOTES

Treat any dump of this endpoint's response as sensitive by default. Prefer
the UniFi integration API over the classic controller REST endpoint when it
covers the same data, since it is less likely to echo private key material
back in a routine read.
