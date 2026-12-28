# xmip-core-authorize-transport

Transport authorization: ordered allow and deny rules on the transport identity — its mechanism, its class, the network the peer address falls in, and the Contract it would carry. A technology of [xmip-core-authorize](https://github.com/xmip-io/xmip-core-authorize).

A rule that names a network reads the address where the identity carries one, an
IPv4 address carried in IPv6 as the IPv4 address it is. Where no address can be
read, the rule refuses, whatever it concludes.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
