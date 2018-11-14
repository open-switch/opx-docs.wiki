OPX developers are in the process of validating FRRouting version 6.0 on OPX version 3.0.0. The following features have been tested:

| Feature | Supported? | Notes |
|:---|:---|:---|
|VRF | ✔️ | NetNS backend |
|OSPFv2 | :heavy_check_mark: | |
|OSPFv2 VRF | :heavy_check_mark: | |
|OSPFv3 | :heavy_check_mark: | |
|BGP IPv4 | :heavy_check_mark: | Tested BGP IPv4 neighborship / route learning |
|BGP IPv6 | :heavy_check_mark: | Tested BGP IPv6 neighborship, Next hop changes with link local and global ipv6 addresses, Local preference with IPv6 , Data traffic check with non-ECMP/ECMP |
|BGP 4-byte AS | :heavy_check_mark: | Only 4 byte ASPlain format is supported|
|BGP Unnumbered | :large_orange_diamond: | BGP unnumbered doesn't work from FRR version 5.0.1. Raised a bug in FRR: https://github.com/FRRouting/frr/issues/3251 |
|BGP Max-paths 64| :heavy_check_mark: | |
|BGP Shutdown Message| :heavy_check_mark: | Tested BGP neighborship shutdown with ENHE |
|BGP Large Community| :heavy_check_mark: | Tested BGP community and large-community attribute |
|BGP BFD (single-hop)| :heavy_check_mark: | Tested using BFDd introduced in FRR 6.0 |
|BGP BFD (multi-hop)| ❌ | Tested using BFDd introduced in FRR 6.0, will file bugs against FRR |
|BGP Route Reflectors | ✔️  |  |
|BGP ECMP | ✔️  |  |
|BGP add-path RX/TX | ✔️  | Tested with IBGP route reflectors where the RR sends multiple paths for the same prefix to client (client to client through RR)  |
|BGP Dynamic Neighbor | ✔️  |  |
|BGP w/ Interface-scoped Addresses | ✔️  |  Tested with BGP ENHE (BGP Unnumbered)|
|BGP Next-hop Self | ✔️  |  |
|BGP MD5 auth | ✔️  |  Tested with peer group and with ENHE |
|eBGP Multi-Hop | ✔️  | There is a bug with multi-hop and TTL security. Workaround is that next-hop has to be flapped for the neighborship to come up. Bug raised: https://github.com/FRRouting/frr/issues/3280 |
|BGP TTL Security | ✔️  | Bug raised: https://github.com/FRRouting/frr/issues/3280 |
|BGP Community Lists | ✔️  |  |
|BGP Routing Policy | ✔️  |  |
|BGP Knobs for Route Selection | ✔️  | Tested route selection using local-pref, MED, and AS-PATH |
|BGP Route Filtering | ✔️  | Tested prefix-list with route-map , Found an iissue on access-list with IPv6: https://github.com/FRRouting/frr/pull/3287  |
|BGP Route-maps | ✔️  |  |
