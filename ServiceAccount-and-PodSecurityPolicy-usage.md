# ServiceAccount and PodSecurityPolicy usage

While investigating privilege problems when adding istio to SCF we saw that SCF
(and fissile) use service accounts (SAs) and pod security policies (PSPs) in a
way that none of us seemed to understand.

The current implementation seems to be based on a misunderstanding how these
actually work, and they can be significantly simplified while maintaining the
same or even better security.

## How do SAs and PSPs work?

Each pod is created using a SA, which will need to have one or more PSPs bound
to it. The pod spec includes a `securityContext` that specifies any required
settings like privilege mode or Linux capabilities.

The admission controller will check each PSP bound to the SA in alphabetical
order to find one that would allow all requested settings from
`securityContext`. If none is found, the pod is not created.

The permissions of the pod will be those requested by the `securityContext`; it
will not get all permissions that the selected PSP potentially allows.  For this
reason it doesn't really matter which PSP was used to validate the request.

## Do we need an unprivileged SA?

Unprivileged SA here shall mean a SA that doesn't have any PSP granting
privileged containers bound to it.

The only time an unprivileged SA makes sense is when the SA also grants the
right to create pods directly, or indirectly via deployments, stateful sets,
etc. In that case restricting the PSP of the SA makes sense, but is only fully
effective as long as there is no other SA in the same namespace that is
privileged.

The problem is that if the pod can create e.g. a stateful set, then the pod spec
can specify the privileged SA and the created pod will become privileged itself
directly.

If the pod can just create another pod, then it can still create an
unprivileged pod with the privileged SA, which then in turn can create a
privileged pod.

All this is is acknowleged in the Kubernetes documentation:
[Privilege escalation via pod creation]:

> **Caution**: System administrators, use care when granting access to pod
> creation. A user granted permission to create pods (or controllers that create
> pods) in the namespace can: read all secrets in the namespace; read all config
> maps in the namespace; and impersonate any service account in the namespace
> and take any action the account could take. This applies regardless of
> authorization mode.

Therefore having additional SAs with restricted PSPs is not providing any
additional security since we already need at least one privileged SA (for
`diego-cell`).

[Privilege escalation via pod creation]:
https://kubernetes.io/docs/reference/access-authn-authz/authorization/#privilege-escalation-via-pod-creation

## Privileged containers and Linux capabilities

Another misunderstanding in the fissile model is the entangling of privileged
mode and the `ALL` capabilities. We have no explicit setting in the rolemanifest
to specify `privileged: true` in the `securityContext`. Instead we have
overloaded `capabilities: [ALL]` to imply it. That is wrong because privileged
mode also implies access to host system devices, which we don't need in most
cases (probably just for `diego-cell` to allow mounting volumes inside the
`garden-runc` containers).

## What should we do?

Note that the following actions are based on assumptions that may turn out
to be false, so some things may be more complex than anticipated.

### Use the privileged PSP everywhere

Get rid of the `bosh_containerization.pod-security-policy` key in the role
manifest.  Use `bosh_containerization.run.service-account` to request a SA with
the exact bindings needed.

### Provide a mechanism to request a privileged containers

Define `bosh_containerization.run.privileged`. It should apply to the
`securityContext` of the container and not of the pod, just like
`bosh_containerization.run.capabilities`. Just like capabilities
are combined, setting a single job to privileged makes all jobs in
the same instance group privileged (because they currently all run
in the same container).

There should be no reason to figure out a value for `allowPrivilegeEscalation`
for the container `securityContext` because the default is

> AllowPrivilegeEscalation is true always when the container is: 1) run as
> Privileged OR 2) has CAP_SYS_ADMIN.

There is a lot of code in fissile dealing with this setting, and none
of it should be needed.

### Get rid of cluster roles

With the exception of Eirini there should be no need to use cluster roles
and cluster role bindings. Try to convert everything to regular roles.

### Document all roles

We have an extensive list of role privileges without documentation why each one
is needed. At a minimum this should be documented inside the role manifest, so
that individual privileges can be removed when they are no longer required.

### Update the documentation

There are references to the current implementation in the wiki: [Managing PSPs]
and [Overriding capabilities] as well as the docs: [capabilities.md]. These need
to be updated to match any changes.

[capabilities.md]: https://github.com/cloudfoundry-incubator/fissile/blob/develop/docs/capabilities.md
[Managing PSPs]: https://github.com/cloudfoundry-incubator/fissile/wiki/Managing-Pod-Security-Policies
[Overriding capabilities]: https://code.cloudfoundry.org/fissile/wiki/Operator-overrides-of-role-capabilities

### Future work

#### Determine more restrictive role binding for Eirini

We should avoid using a ClusterRole that grants every right on the cluster, as
that is practically the same as disabling RBAC. We should create a SA in the
`EIRINI_KUBE_NAMESPACE` and then use a rolebinding in the SCF namespace that
references this SA.

See also: [Can I connect one service account to multiple namespaces - Stack Overflow?](https://stackoverflow.com/questions/53960516/can-i-connect-one-service-account-to-multiple-namespaces-in-kubernetes)

#### Determine how to enable Istio

Once the use of PSPs has been simplified we need to figure out how to configure
istio without granted excessive privileges when the user doesn't want to use
istio.

The Github PR for this is: [Add permission definitions for Istio automatic sidecar injection #2082 SCF](https://github.com/SUSE/scf/pull/2082)

Maybe also check: [Istio install failed when PSP enabled #6806 istio](https://github.com/istio/istio/issues/6806).

#### Limit the scope of the test service accounts

The brains acceptance tests currently require a cluster role with wide privileges.
It should be possible to limit this to a single namespace, plus a cross-namespace
service account, similar to Eirini.

## Authors

Jan Dubois <jan.dubois@suse.com> and Thulio Ferraz Assis <thulio.assis@suse.com>
