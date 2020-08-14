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

Then, copy and paste this configuration into the file `enable_envoy_extauth.yaml`:

`enable_envoy_extauth.yaml`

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
Then, copy and paste this configuration into the file `enable_envoy_als.yaml`:

`enable_envoy_als.yaml`
```yaml

apiVersion: networking.istio.io/v1alpha3
kind: EnvoyFilter
metadata:
  name: istio-policy
  namespace: istio-system
spec:
  configPatches:
  - applyTo: NETWORK_FILTER
    match:
      context: SIDECAR_INBOUND
      listener:
        filterChain:
          filter:
            name: "envoy.http_connection_manager"
    patch:
      operation: MERGE
      value:
        typed_config:
          "@type": "type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager"
          access_log:
            - name: envoy.access_loggers.http_grpc
              typed_config:
                "@type": "type.googleapis.com/envoy.extensions.access_loggers.grpc.v3.HttpGrpcAccessLogConfig"
                common_config:
                  log_name: istio-telemetry.istio-system
                  grpc_service:
                    google_grpc:
                      target_uri: istio-telemetry.istio-system:9091
                      stat_prefix: istio-telemetry.istio-system
                additional_request_headers_to_log:
                - :authority
                - content-type
  - applyTo: NETWORK_FILTER
    match:
      context: SIDECAR_INBOUND
      listener:
        filterChain:
          filter:
            name: "envoy.tcp_proxy"
    patch:
      operation: MERGE
      value:
        typed_config:
          "@type": "type.googleapis.com/envoy.extensions.filters.network.tcp_proxy.v3.TcpProxy"
          access_log:
            - name: envoy.access_loggers.tcp_grpc
              typed_config:
                "@type": "type.googleapis.com/envoy.extensions.access_loggers.grpc.v3.TcpGrpcAccessLogConfig"
                common_config:
                  log_name: istio-telemetry.istio-system
                  grpc_service:
                    google_grpc:
                      target_uri: istio-telemetry.istio-system:9091
                      stat_prefix: istio-telemetry.istio-system
```

Run these commands to enable Ext-Authz and Access Log Service in the istio sidecar proxies.
```bash
kubectl apply -f enable_envoy_extauth.yaml
```
```bash
kubectl apply -f enable_envoy_als.yaml
```
Now ext-authz and access log report are enabled and working so we just need to disable Mixer Client.

Using the same istioctl from the decompressed file, run the following command:

```bash
istioctl install --set profile=demo --set values.prometheus.enabled=true --set values.telemetry.v1.enabled=false --set values.telemetry.v2.enabled=false --set values.pilot.policy.enabled=true --set components.policy.enabled=true --set components.telemetry.enabled=true  --set meshConfig.disablePolicyChecks=true --set meshConfig.disableMixerHttpReports=true
```

And then you are done! This version of Mixer Server will now run without using Mixer Client!

Note, there are some differences between Ext-Authz and Access Log Report and Mixer Client:

-The new version only reports inbound requests instead of both inbound and outbound.

-For migration when both Envoy gRPC Access Log Service and Mixer Client Report are enabled, you can use the attribute `context.reporter.uid` (which will have the value “envoy_accesslog_service”) for messages sent via Envoy Accesslog Service. This allows you to distinguish during the time when there are double reports.

-AccessLog requires headers to be specified in the configurations above. This can be seen with :authority and content-type. It uses content-type to distinguish between http and grpc and it uses :authority to get the host.

-Mixer is periodic report for TCP connections but for ALS it only reports when connection closes.

-connection.mtls is also set to unknown with Access Log Service.

### Transition to version 1.8 

From a new directory, get the correct istio build which points to the correct Mixer docker image.

```bash
wget https://storage.googleapis.com/istio-build/dev/1.8-alpha.9200d4ac35456a5a068fdc082cb20b401a92f971/istio-1.8-alpha.9200d4ac35456a5a068fdc082cb20b401a92f971-linux-amd64.tar.gz
```
Uncompress the directory:
```bash
tar -xf istio-1.8-alpha.9200d4ac35456a5a068fdc082cb20b401a92f971-linux-amd64.tar.gz
```
Enter the directory:
```bash
cd ./istio-1.8-alpha.9200d4ac35456a5a068fdc082cb20b401a92f971-linux-amd64/bin/
```
Using the istioctl executable, run:
```bash
istioctl install --profile=demo
```
Note, this must be run with a version 1.8 or higher or it may disable Mixer Server. 

At this point, you are now running istio version 1.8 with a functional Mixer server.

