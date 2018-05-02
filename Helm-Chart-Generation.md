
Next to the templatized for of the kube configuration files, fissile also generates 4 yaml value files containing default configurations:
- `scf-config.yml`
- `scf-sizing.yml`
- `scf-secrets.yml`
- `scf-certs.yml`
These files are used by the operator to configure SCF prior to deployment. 

## scf-config.yml

> See example [here](https://github.com/SUSE/cloudfoundry/blob/vladi-design/design/helm-chart-generation/scf-values.yml).

This file contains all environment variables defined in the role manifest that are not secrets.

They are all under a key named `config`.

Required vars that have no value must be first in the list. These *must* be set by the operator before deployment can start.

Vars that are not required are commented out, and are last in the list.

There should be an empty line between each var definition.

The description of each var from the role manifest is transformed into a comment and placed before the var's key.
Examples from the role manifest are transformed into human readable text and appended to the var's comment.

Comments should be wrapped with an 80 character limit.

## scf-secrets.yml

> See example [here](https://github.com/SUSE/cloudfoundry/blob/vladi-design/design/helm-chart-generation/scf-secrets.yml).

This file contains all the environment variables in the role manifest that are secrets and have a generator type of `password`.

This file is generated in the same fashion as `scf-config.yml`, with the following differences.

All vars placed under a key named `secrets`.

For vars that have `immutable: true`, the comments are appended with the line `Cannot be rotated`.

> Spike: investigate using `pre-install` hooks for secrets

## scf-certs.yml

> See example [here](https://github.com/SUSE/cloudfoundry/blob/vladi-design/design/helm-chart-generation/scf-certs.yml).

This file contains all the environment variables in the role manifest that are secrets and have a generator type that's not `password`.

This file is generated in the same fashion as `scf-config.yml`, with the following differences.

All vars placed under a key named `certs`.

For each var, the certificate generation information is transformed into human readable text, and appended to the var's comment. This helps the operator understand how to manually generate certificates, if required.


## scf-sizing.yml

> See example [here](https://github.com/SUSE/cloudfoundry/blob/vladi-design/design/helm-chart-generation/scf-sizing.yml).

This file contains a list of all non-dev roles in the role manifest. Each key contains subkeys for changing how many containers are run for the respective role and the size of each container.

They are all under a key named `sizing`.

The description of each role from the role manifest is transformed into a comment and placed before the role's key.
> Note: The role manifest doesn't include descriptions for roles yet

The minimum and maximum instance counts are transformed into human readable text and added as a comment before the `count` key for each role. If a role cannot be scaled, the text `The [ROLE] role cannot be scaled` is added instead.

A `disk-sizes` key is added only for roles that require persistence.

There should be an empty line between each role definition.

Comments should be wrapped with an 80 character limit.

The sizing values are qualitatively different from the other configuration values.
They will be used for setting non-string values in the kube templates and other features like:
- setting replica counts
- setting container resource limits
- setting replica count values in environment variables for self-clustering roles (to replace [code that talks to the Kube API](https://github.com/SUSE/scf/blob/9059d23cc0e59bcf5474181fdbe974acfd6d0ea9/container-host-files/etc/hcf/config/scripts/configure-HA-hosts.sh#L15))
- boolean logic to disable roles that have a count of `0`


## Template generation

```yaml

# A section for validation pieces
{{- if sizing.mysql.count < 1 || sizing.mysql.count > 3}}
  # Fail fast
  # TODO: find out the proper way to error out
{{- end }}


{{- if sizing.mysql.count != 0}}
# Section for versions and metadata
# Best practices from: https://docs.helm.sh/chart_best_practices/#standard-labels
---
apiVersion: {{ .overrides.statefulSet.apiVersion | default "v1" | quote }}
kind: StatefulSet
metadata:
  labels:
    heritage: {{ .Release.Service }}
    release: {{ .Release.Name }}
    chart: {{ .Chart.Name }}-{{ .Chart.Version \| replace "+" "_" }}
    app: scf-mysql
    component: mysql
    scf-role-name: mysql
    scf-version: scf-2.1.0-alpha.cf265
  name: mysql
spec:
  replicas: {{ .sizing.mysql.count }}
  serviceName: mysql-set
  template:
    metadata:
      labels:
        app: scf-mysql
        scf-role-name: mysql
      name: mysql
    spec:
      containers:
      - name: mysql
        # Image information
        # See https://docs.helm.sh/chart_best_practices/#imagepullpolicy for
        # the imagePullPolicy best practice
        image: splatform/scf-mysql:f49aa7067c0c05e7f3e69930dcf8f544b2144b8b
        imagePullPolicy: {{ default "" .overrides.imagePullPolicy | quote }}

        # Probes
        livenessProbe:
          initialDelaySeconds: {{ .overrides.livenessProbe.mysql.initialDelaySeconds | default 600 }}
          tcpSocket:
            port: 2289
        readinessProbe:
          httpGet:
            path: /
            port: 9200
            scheme: HTTP

        # Ports - unclear whether this should be templatized
        ports:
        - containerPort: 3306
          name: mysql
          protocol: TCP

        # Volumes
        volumeMounts:
        - mountPath: /var/vcap/store
          name: mysql-data

        env:
        # Secrets
        - name: CCDB_ROLE_PASSWORD
          valueFrom:
            secretKeyRef:
              key: ccdb-role-password
              name: secret-1
        # Required values
        - name: DOMAIN
          value: {{ required "DOMAIN configuration missing" .Values.env.DOMAIN | quote }}
        # Meta values
        - name: KUBERNETES_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        # Values
        - name: HCF_LOG_HOST
          value: {{ .Values.config.HCF_LOG_HOST | quote }}
        # Sizing (always include the count for the current role, plus the ones detected
        # as dependencies by the role manifest templates)
        - name: KUBE_SIZING_MYSQL_COUNT
          value: {{ .Values.sizing.mysql.count }}
        # Certificates
        - name: HCP_CA_CERT
          valueFrom:
            secretKeyRef:
              key: hcp-ca-cert
              name: secret-1

      dnsPolicy: {{ .overrides.dnsPolicy.mysql | default "ClusterFirst" | quote }}
      restartPolicy: {{ .overrides.restartPolicy.mysql | default "Always" | quote }}
  volumeClaimTemplates:
  - metadata:
      annotations:
        volume.beta.kubernetes.io/storage-class: {{ .overrides.storageClass | default "persistent" | quote }}
      name: mysql-data
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: {{ .sizing.mysql.diskSizes.mysqlData }}G
{{- end }}
{{- if sizing.mysql.count != 0}}
---
apiVersion: {{ .overrides.service.apiVersion | default "v1" | quote }}
items:
- apiVersion: {{ .overrides.service.apiVersion | default "v1" | quote }}
  kind: Service
  metadata:
    app: scf-mysql
    name: mysql-set
  spec:
    ports:
    - name: mysql
      port: 3306
      protocol: TCP
      targetPort: 0
    selector:
      scf-role-name: mysql
    # TODO: the user should be able to control how services are exposed (but 
    # without the ability to stop the cluster for working). Applies to "public"
    # ports
    clusterIP: None
    type: ClusterIP
kind: List
{{- end }}
```

## Handling HA

1. HOSTNAME should be set in `run.sh`.
2. Current index should be set in `run.sh`, if not already set by an env script 
   (we can detect index by parsing `foo-0` from running `hostname`)
   For things that are not stateful sets, we can keep the current strategy of
   generating a number from the random name of the pod.
3. The list of hostnames from the cluster should be set (if possible) by the
   helm template. Don't detect the domain suffix. Use a default, and expose the
   option to the user.
4. The count of peers in the cluster should be set by the helm template. The env 
   vars are constructed like this: `KUBE_SIZING_[ROLE]_COUNT`. Inclusion 
   in a role's helm template is based on the same rules as other role manifest
   variables.
5. Readiness and liveness probes for stateful sets ensure that index N is not
   started until index N-1 is live and ready. We need to make sure that all
   stateful sets can start properly in an ordered fashion.