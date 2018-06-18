This proposal describes changes we have to make in order for fissile releases to support more complex settings and to advance the project towards [this](https://docs.google.com/document/d/1_IvFf-cCR4_Hxg-L7Z_R51EKhZfBqlprrs5NgC2iO2w) proposal. 

Initial support will cover job-based property definitions.
i.e. the implementation will only be interested in the `instance_groups[].jobs[].properties` keys in the deployment manifest.
See [here](https://bosh.io/docs/manifest-v2/#instance-groups) for more information.

## Configgin changes

Configgin needs to have a new flag (`--bosh-deployment-manifest, -b`) that allows the caller to specify a path to a bosh deployment manifest.
When rendering, configgin will load the deployment manifest and use the properties defined there.
Priorities:
- bosh deployment manifest
- environment (via `env2conf.yml`)
- defaults (via `job_config.json`)

## Role manifest changes

A new configuration variable type will be implemented: "deployment-manifest".
These will be rendered in `values.yaml` but not in any pod spec.

## Helm chart changes

`fissile build helm` will accept an optional flag `--deployment-manifest-template, -t` that specifies a template file to be included in the generated helm chart.
The template file needs to define a secret named `deployment-manifest`.

### Pod spec changes

Pod specs will mount the `deployment-manifest` secret to `/opt/fissile/deployment-manifest/`.
The pod's entrypoint (`run.sh`) will pass this file as an argument to `configgin` using the `--bosh-deployment-manifest` flag.

## Examples


### Role manifest

```yaml
---
configuration:
  variables:
    - name: ROUTER_CERTS
      type: "deployment-manifest"
      secret: true
      description: >
        A list of certificates for configuring the router.
        E.g.:
        secrets:
          ROUTER_CERTS:
            - cert_chain: |
               -----BEGIN CERTIFICATE-----
               ----END CERTIFICATE-----
              private_key: |
               -----BEGIN EXAMPLE ENCRYPTED PRIVATE KEY-----
               -----END EXAMPLE ENCRYPTED PRIVATE KEY-----
            - cert_chain: |
               -----BEGIN CERTIFICATE-----
               -----END CERTIFICATE-----
              private_key: |
               -----BEGIN EXAMPLE ENCRYPTED PRIVATE KEY-----
               -----END EXAMPLE ENCRYPTED PRIVATE KEY-----
```

### Deployment manifest secret

```yaml
---
apiVersion: v1
kind: Secret
metadata:
  name: deployment-manifest
type: Opaque
data:
  deployment-manifest: {{ include "deployment-manifest" . | b64enc | quote }}
```

### Deployment manifest template

```yaml
{{- define "deployment-manifest" -}}
---
instance_groups:
- name: router
  release: routing
  properties:
    router:
    tls_pem:
      {{- range .Values.secrets.ROUTER_CERTS }}
      - cert_chain: {{ .cert_chain | quote}}
        private_key: {{ .private_key | quote}}
      {{- end}}
{{- end -}}
```

### Pod spec

```yaml
  template:
    metadata:
      annotations:
        ...
        # Checksum to make sure pods get restarted if the deployment manifest changes
        checksum/config: {{ include (print $.Template.BasePath "/deployment-manifest.yaml") . | sha256sum }}
        ...
      labels:
        app: hello
    spec:
      volumes:
      # Volume for the deployment manifest
      - name: secret-volume
        secret:
          secretName: deployment-manifest
      containers:
      - image: splatform/fissile-stemcell-opensuse:42.3-3.gc7b3cc2-29.103
        ...
        # Volume mount for the deployment manifest
        volumeMounts:
        - name: secret-volume
          readOnly: true
          mountPath: "/opt/fissile/deployment-manifest/"
```
