OPX developers are in the process of validating FRRouting version 6.0 on OPX version 3.0.0. The following features have been tested:

| Feature | Supported? | Notes |
|:---|:---|:---|
|OSPFv2 | :heavy_check_mark: | |
|OSPFv2 VRF | :heavy_check_mark: | |
|OSPFv3 | :heavy_check_mark: | |
|BGP IPv4 | :heavy_check_mark: | Tested BGP IPv4 neighborship / route learning |
|BGP IPv6 | :heavy_check_mark: | Tested BGP IPv6 neighborship, Next hop changes with link local and global ipv6 addresses, Local preference with IPv6 , Data traffic check with non-ECMP/ECMP |
|BGP 4-byte AS | :heavy_check_mark: | Only 4 byte ASPlain format is supported|
|BGP Unnumbered | :large_orange_diamond: | BGP unnumbered doesn't work from FRR version 5.0.1. Raised a bug in FRR: https://github.com/FRRouting/frr/issues/3251 |
|BGP max-paths 64| :heavy_check_mark: | |
|BGP IPv4 | :heavy_check_mark: | Tested BGP IPv4 neighborship / route learning |
|BGP IPv4 | :heavy_check_mark: | Tested BGP IPv4 neighborship / route learning |