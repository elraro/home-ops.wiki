For a basic BGP configuration, you need the following:

* A Mikrotik router RouterOS 7 (well, this guide is for this devices, so...).
* The router's AS number (please, use a private number for the [AS number](https://networklessons.com/bgp/bgp-private-and-public-as-range)).
* The MetalLB's AS number (same).
* The IP address range in CIDR format.

As an example, my configuration:

```
---
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: metallb
  namespace: metallb-system
spec:
  interval: 5m
  chart:
    spec:
      chart: metallb
      version: 0.12.1
      sourceRef:
        kind: HelmRepository
        name: metallb-charts
        namespace: flux-system
  install:
    createNamespace: true
    remediation:
      retries: 3
  upgrade:
    remediation:
      retries: 3
  values:
    configInline:
      peers:
        - peer-address: 192.168.202.1
          peer-asn: 65534
          my-asn: 65533
      address-pools:
        - name: home
          protocol: bgp
          addresses:
            - "${METALLB_RANGE_HOME}"
          auto-assign: false
        - name: work
          protocol: bgp
          addresses:
            - "${METALLB_RANGE_WORK}"
          auto-assign: false
```

The `peer-address` is the IP address of your Mikrotik router. I have used as `peer-asn` 65534 and for `my-asn` 65533.

