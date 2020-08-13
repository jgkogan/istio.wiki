## OOP Adapter Support - Enabling Envoy Ext-Authz and gRPC Access Log Service

Get the correct istio build which points to the correct Mixer docker image.

```bash
wget https://storage.googleapis.com/istio-build/dev/1.7-alpha.7835cb567e4ffdf47a5ed5753c86bae290052bb0/istio-1.7-alpha.7835cb567e4ffdf47a5ed5753c86bae290052bb0-linux-amd64.tar.gz
```
Uncompress the directory:
```bash
tar -xf istio-1.7-alpha.7835cb567e4ffdf47a5ed5753c86bae290052bb0-linux-amd64.tar.gz
```
Enter the directory:
```bash
cd ./istio-1.7-alpha.7835cb567e4ffdf47a5ed5753c86bae290052bb0-linux-amd64/bin/
```
Using the istioctl executable, run:
```bash
istioctl install --set profile=demo --set values.prometheus.enabled=true --set values.telemetry.v1.enabled=true --set values.telemetry.v2.enabled=false --set values.pilot.policy.enabled=true --set components.policy.enabled=true --set components.telemetry.enabled=true  --set meshConfig.disablePolicyChecks=false --set meshConfig.disableMixerHttpReports=false
```
This will install istio with a version of Mixer that can enable Ext-Authz for Mixer Check and Accesslog Service for Mixer Report.

Then, copy and paste this configuration into the file enable_envoy_extauth.yaml:
enable_envoy_extauth.yaml

```yaml

apiVersion: networking.istio.io/v1alpha3
kind: EnvoyFilter
metadata:
  name: istio-policy
  namespace: istio-system
spec:
  configPatches:
  - applyTo: HTTP_FILTER
    match:
      context: SIDECAR_INBOUND
      listener:
        filterChain:
          filter:
            name: envoy.http_connection_manager
            subFilter:
              name: envoy.router 
    patch:
      operation: INSERT_BEFORE
      value:
        name: envoy.ext_authz
        typed_config:
          "@type": "type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz"
          grpc_service:
            google_grpc:
              target_uri: istio-policy.istio-system:9091
              stat_prefix: istio-policy.istio-system

            timeout: 5s


```
