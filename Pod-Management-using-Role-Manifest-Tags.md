
All roles are deployed as stateful sets. Indexes and rolling updates are useful and most similar to how BOSH works.

## Supported role tags

|Role Tag|Description
|---|---|
|active-passive|Fissile will setup a special readiness probe that alters a label for the pods, used by the load balancing service as a selector.
|sequential-startup|Pods will be part of a StatefulSet that has an `OrderedReady` `podManagementPolicy`. All other roles will be StatefulSets with a `Parallel` `podManagementPolicy`.
|stop-on-failure|A `bosh-task` with the tag `stop-on-failure` is a basic Pod that won't restart, even if it fails. This can be used to run tests where you need it to fail, and not restart the pod.

## Role tag compatibility
|active-passive    |sequential-startup|stop-on-failure   |deployment type         |`spec.index`     |`spec.bootstrap`                  |service       |comments
|---               |---               |---               |---                     |---              |---                               |---           |---
|×                 |×                 |                  |Parallel StatefulSet    |arbitrary number |`false`                           |Load Balancing|
|×                 |:white_check_mark:|                  |OrderedReady StatefulSet|the pod's index† |if no other pod running this image|Load Balancing|
|:white_check_mark:|×                 |                  |Parallel StatefulSet    |arbitrary number |`false`                           |Load Balancing|required A/P healthcheck
|:white_check_mark:|:white_check_mark:|                  |OrderedReady StatefulSet|the pod's index† |if no other pod running this image|Load Balancing|required A/P healthcheck
|×                 |×                 |                  |Parallel StatefulSet    |arbitrary number |`false`                           |×             |
|×                 |:white_check_mark:|                  |OrderedReady StatefulSet|the pod's index† |if no other pod running this image|×             |
|:white_check_mark:|×                 |                  |N/A                     |N/A              |N/A                               |N/A           |not supported
|:white_check_mark:|:white_check_mark:|                  |N/A                     |N/A              |N/A                               |N/A           |not supported

†: the pod's [ordinal index](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/#pods-in-a-statefulset) is the number in the pod name; for example, the pod `foo-0` has an index of `0`.

> Fissile should validate tag usage and throw an error if an unsupported combination is used.

## Load Balancing Service

The service is created with the proper `skiff-role-name` selector:

```yaml
apiVersion: v1
kind: Service
metadata:  
    name: routing-api
    namespace: cf
spec:  
    clusterIP: 10.254.115.98
    ports:  
    - name: routing-api
      port: 3000
      protocol: TCP
      targetPort: routing-api
    selector:
      skiff-role-name: routing-api
    sessionAffinity: None
    type: ClusterIP
status:
    loadBalancer: {}
```

## Default readiness probe

The default readiness probe must check if all monit processes are up and running. Sample implementation:

```sh
if [ -z "$(monit summary | grep Process | grep -v running)" ]
then
  exit 0
else
  exit 1
fi
```

The default readiness probe cannot be changed.
It should be built into images by fissile, at `/opt/fissile/readiness-probe.sh`. The readiness probe for roles should then look something like:

```yaml
readinessProbe:
  exec:
    command:
    - /opt/fissile/readiness-probe.sh
  initialDelaySeconds: 5
  periodSeconds: 5
```

## Active/Passive roles

When the `active-passive` tag is present, the load balancing service has an extra selector for `skiff-role-active`:

```yaml
    selector:
      skiff-role-active: "true"
      skiff-role-name: routing-api
```

> Important: by default all pods that have an `active-passive` tag are started with `skiff-role-active: "false"`


Active/Passive roles also need to specify an extra script for checking whether the role is active. Example:

```yaml
- name: routing-api
  tags: [active-passive]
  jobs:
  - name: routing-api
    release_name: routing
  processes:
  - name: metron_agent
  - name: routing-api
  run:
    active-passive-probe: '/var/vcap/jobs/routing-api-check/bin/routing-api-ready.sh' 
```

> The `/var/vcap/jobs/routing-api-check/bin/routing-api-ready.sh` script needs to be rendered as part of a BOSH job.

The script is embedded by fissile within the default readiness probe.
For the above example, `/opt/fissile/readiness-probe.sh` would look like this:

```sh
if `/var/vcap/jobs/routing-api-check/bin/routing-api-ready.sh` then
    kubectl label --overwrite pods `hostname` --namespace $KUBERNETES_NAMESPACE skiff-role-active=true 
else
    kubectl label --overwrite pods `hostname` --namespace $KUBERNETES_NAMESPACE skiff-role-active=false 
fi

if [ -z "$(monit summary | grep Process | grep -v running)" ]
then
  exit 0
else
  exit 1
fi
```

> Important: stemcells need to include the `kubectl` CLI, to facilitate the `active-passive-probe.sh` script.


## Tag usage for scf

The general rules:

- if something needs locket, it will be active/passive
- if something connects to a DB, it should start sequentially since at some point it might need to run migrations
- if a role's service address is not being used, it should be headless

> Note: services are referenced as both `<role>.((KUBE_SERVICE_DOMAIN_SUFFIX))` as well as `<role>.((KUBERNETES_NAMESPACE))`.
> This is inconsistent. We should only be using `<role>.((KUBE_SERVICE_DOMAIN_SUFFIX))`.

|role|tags
|---|---|
|syslog-scheduler|(service not used)
|adapter|
|consul|
|nats|(service needed for other roles to communicate with nats)
|mysql|`sequential-startup` (doesn't need a service - it's proxied by mysql-proxy, need ordered startup to ensure healthy clustering, uses `spec.bootstrap` to perform initialization)
|postgres|`sequential-startup`
|cf-usb|`sequential-startup` (connects to a DB)
|diego-api|`active-passive`,`sequential-startup` (uses locket to grab a lock, connects to a db)
|router|
|tcp-router|
|routing-api|`active-passive`,`sequential-startup` (uses locket to grab a lock, connects to a db and performs migrations)
|api|`sequential-startup` (connects to db, only the replica with `spec.bootstrap == true` runs migrations)
|cc-worker|(service not used)
|blobstore|
|cc-clock|(service not used)
|doppler|(doesn't need a service, advertises itself)
|log-api|
|diego-brain|`active-passive` (uses locket to grab a lock)
|cc-uploader|
|diego-access|
|nfs-broker|`sequential-startup` (connects to a DB)
|diego-cell|(service not used)
|acceptance-tests-brain|`stop-on-failure`
|acceptance-tests|`stop-on-failure`
|smoke-tests|`stop-on-failure`
|secret-generation|
|post-deployment-setup|
|credhub-user|
|autoscaler-postgres|
|autoscaler-api|
|autoscaler-metrics|
|autoscaler-actors|
|autoscaler-smoke|`stop-on-failure`
