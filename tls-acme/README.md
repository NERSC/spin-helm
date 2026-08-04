# Spin ACME Helm subchart

`spin-acme` obtains and renews TLS certificates with the ACME HTTP-01 challenge on NERSC Spin. It is a reusable Helm subchart: it does not depend on a particular parent chart, application Service name, or parent helper template.

The subchart creates:

- a TLS Secret, initially populated with a self-signed certificate;
- a stable solver Service;
- a CronJob whose temporary Pod serves ACME challenge files and updates the TLS Secret.

The subchart does not create or modify an application Ingress. The consuming chart continues to own all application routing and has only three integration responsibilities:

1. Route `/.well-known/acme-challenge/` for every public hostname to the solver Service.
2. Keep the application's normal routes for every public hostname.
3. Reference the same TLS Secret that `spin-acme` updates.

The solver Service normally has no endpoints. It receives an endpoint only while a certificate issuance or renewal Job is running.

## Prerequisites

- Helm 3 and access to the target Kubernetes namespace.
- Public DNS for every requested hostname, resolving to the Spin Ingress endpoint.
- Unauthenticated public HTTP access to `/.well-known/acme-challenge/`.
- A kubeconfig Secret whose credentials can create or update the TLS Secret in the release namespace.
- A valid NERSC UID and GID when required by the Spin namespace security policy.
- The consuming chart, this subchart, the Ingress, and the kubeconfig Secret in the same namespace.

Only public certificate names belong in `externalHosts`, for example `app.example.org`. An internal Spin service hostname should not be included unless it is publicly resolvable and eligible for an ACME certificate.

## Add the subchart

Add the dependency to the consuming chart's `Chart.yaml`. The recommended `tls-acme` alias provides a consistent values key and resource-name suffix:

```yaml
dependencies:
  - name: spin-acme
    alias: tls-acme
    version: 0.2.0
    repository: file://./dependencies/tls-acme
    condition: tls-acme.enabled
```

Change `repository` to the actual local or published chart location. For a vendored chart, one possible layout is:

```text
my-application/
├── Chart.yaml
├── Chart.lock
├── dependencies/
│   └── tls-acme/
└── charts/
    └── spin-acme-0.2.0.tgz
```

Update dependencies after adding or changing the subchart:

```bash
helm dependency update ./my-application
```

Commit `Chart.lock` for reproducible builds. Once a lock file exists, CI can restore the locked dependencies with:

```bash
helm dependency build ./my-application
```

## Configure values

Keep the optional dependency disabled in the consuming chart's default `values.yaml`:

```yaml
tls-acme:
  enabled: false
```

Enable and configure it in an environment-specific values file:

```yaml
# values-production.yaml
tls-acme:
  enabled: true

  email: user@example.org
  externalHosts:
    - app.example.org
    - www.app.example.org

  podSecurityContext:
    fsGroup: 67890

  securityContext:
    capabilities:
      drop:
        - ALL
    readOnlyRootFilesystem: false
    runAsNonRoot: true
    runAsUser: 12345

  kubeconfig:
    secretName: kubeconfig

  cert:
    # Empty means <release-name>-tls.
    secretName: ""

  acme:
    # Validate with staging first; use letsencrypt for production.
    server: letsencrypt_test
    webRoot: /tmp/acme-webroot

  service:
    type: ClusterIP
    port: 8080

  cronJob:
    schedule: "5 12 1 */2 *"
```

When enabled, `email` must be non-empty and `externalHosts` must contain at least one hostname; template rendering fails otherwise.

The main values are:

| Value | Default | Purpose |
| --- | --- | --- |
| `email` | `""` | ACME account email; required |
| `externalHosts` | `[]` | Public DNS names to place on the certificate; at least one is required |
| `kubeconfig.secretName` | `kubeconfig` | Secret name and data key containing the kubeconfig |
| `cert.secretName` | `""` | TLS Secret to update; empty means `<release-name>-tls` |
| `acme.server` | `letsencrypt_test` | ACME server understood by the certificate image |
| `service.port` | `8080` | HTTP-01 solver Service and container port |
| `cronJob.schedule` | `5 12 1 */2 *` | Renewal schedule in Kubernetes CronJob syntax |
| `podSecurityContext.fsGroup` | unset | Spin group ID when required by namespace policy |
| `securityContext.runAsUser` | unset | Spin user ID when required by namespace policy |

Email addresses, hostnames, UIDs, and GIDs remain visible in rendered Kubernetes objects. Keep credentials in Kubernetes Secrets and never commit a kubeconfig.

## Create the kubeconfig Secret

The Secret must exist before installing the consuming release. With the default value, create a Secret named `kubeconfig` containing a data key with the same name:

```bash
kubectl -n <namespace> create secret generic kubeconfig \
  --from-file=kubeconfig=<path-to-kubeconfig>
```

The Secret name and data key must match because the Job reads `/kube/<secretName>`. For a custom name:

```bash
kubectl -n <namespace> create secret generic acme-kubeconfig \
  --from-file=acme-kubeconfig=<path-to-kubeconfig>
```

```yaml
tls-acme:
  kubeconfig:
    secretName: acme-kubeconfig
```

Give these credentials only the permissions needed to create or update the configured TLS Secret in the release namespace.

## Integrate the application Ingress

The example below is complete and does not assume any consuming-chart helper or fixed application Service. First describe the application's public routes in the consuming chart's values:

```yaml
applicationIngress:
  paths:
    - path: /api
      pathType: Prefix
      service:
        name: my-api
        port: 80
    - path: /
      pathType: Prefix
      service:
        name: my-frontend
        port: 80
```

Then add a consuming-chart-owned Ingress template:

```gotemplate
{{- $tlsAcme := index .Values "tls-acme" -}}
{{- if $tlsAcme.enabled -}}
{{- $tlsAcmeChart := index .Subcharts "tls-acme" -}}
{{- $tlsSecretName := default (printf "%s-tls" .Release.Name) $tlsAcme.cert.secretName -}}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Release.Name }}-public
spec:
  tls:
    - hosts:
      {{- range $tlsAcme.externalHosts }}
        - {{ . | quote }}
      {{- end }}
      secretName: {{ $tlsSecretName | quote }}
  rules:
  {{- range $tlsAcme.externalHosts }}
    - host: {{ . | quote }}
      http:
        paths:
          - path: /.well-known/acme-challenge/
            pathType: Prefix
            backend:
              service:
                name: {{ include "spin-acme.solverServiceName" $tlsAcmeChart }}
                port:
                  number: {{ $tlsAcme.service.port }}
        {{- range $.Values.applicationIngress.paths }}
          - path: {{ .path }}
            pathType: {{ .pathType }}
            backend:
              service:
                name: {{ .service.name }}
                port:
                  number: {{ .service.port }}
        {{- end }}
  {{- end }}
{{- end }}
```

Use `index` for `tls-acme` because the alias contains a hyphen. Check `enabled` before accessing nested subchart values or `.Subcharts`; a disabled conditional dependency may not provide its complete defaults or subchart context.

If the application already has an Ingress, merge the TLS entry, public-host rules, and challenge path into its existing `spec`. Do not add a second `spec:` or `rules:` key. Every public hostname must retain the complete application route set. Kubernetes chooses the longest matching path, so the ACME challenge route takes precedence over a normal `/` route.

An internal Spin hostname may remain as a separate rule. It does not need the solver path unless it is also listed in `externalHosts`.

## Validate and install

Render the consuming chart with the dependency both disabled and enabled:

```bash
helm lint ./my-application
helm template test ./my-application --namespace <namespace>

helm lint ./my-application -f values-production.yaml
helm template test ./my-application \
  --namespace <namespace> \
  -f values-production.yaml
```

In the enabled output, confirm that:

- every public hostname appears in both `spec.tls[].hosts` and `spec.rules[].host`;
- the Ingress TLS Secret matches `CERT_SECRET_NAME` in the CronJob;
- the challenge backend matches the solver Service name and port;
- every public hostname retains all normal application paths;
- no placeholder such as `<namespace>` remains in a Kubernetes field.

Install or upgrade the consuming chart:

```bash
helm upgrade --install <release-name> ./my-application \
  --namespace <namespace> \
  -f values-production.yaml \
  --render-subchart-notes
```

`--render-subchart-notes` displays the generated resource names and initial certificate commands.

## Request the first certificate

The subchart creates an initial self-signed TLS Secret so that the Ingress can reference an existing Secret. After installation, manually trigger the first ACME request:

```bash
kubectl -n <namespace> create job \
  --from=cronjob/<release-name>-tls-acme-cron \
  <release-name>-tls-acme-initial
```

The names above assume the recommended `tls-acme` alias. A different alias or a name override changes the generated CronJob and solver Service names; use the names printed by `--render-subchart-notes`.

Watch the Job and inspect its logs:

```bash
kubectl -n <namespace> get pods --watch
kubectl -n <namespace> logs -f job/<release-name>-tls-acme-initial
```

While the Job is running, the solver Service should have an endpoint:

```bash
kubectl -n <namespace> get endpoints <release-name>-tls-acme-solver
```

After success, inspect the Secret and test the certificate served by the public endpoint:

```bash
kubectl -n <namespace> get secret <release-name>-tls
curl -Iv https://app.example.org/
```

Use the configured `cert.secretName` instead when it is not empty. Start with `letsencrypt_test`; after the complete flow succeeds, change `acme.server` to `letsencrypt` for production issuance.

To repeat a manual request, choose a new Job name or delete the previous manual Job first.

## Certificate Secret lifecycle

The initial Secret is a Helm `pre-install` hook with a `before-hook-creation` delete policy. Consequently:

- `helm uninstall` does not delete the Secret;
- a later fresh install deletes an existing same-name Secret before creating a new self-signed Secret;
- you should back up the issued Secret before reinstalling if the existing key and certificate must be preserved.

After uninstalling, delete an unused certificate only after confirming that no other Ingress or workload references it:

```bash
kubectl -n <namespace> delete secret <release-name>-tls
```

## Troubleshooting

- **Solver Service has no endpoints between Jobs:** this is expected; the solver Pod exists only during issuance or renewal.
- **Solver Service has no endpoints during a Job:** inspect the Pod startup failure and compare its labels with the Service selector.
- **HTTP-01 validation fails:** verify public DNS, unauthenticated HTTP access, the challenge backend, and the solver endpoint while the Job runs.
- **Issued certificate is not served:** confirm that the Ingress and CronJob use the same Secret name and that the Ingress controller has reloaded it.
- **Kubeconfig file is not found:** ensure the Secret data key exactly matches `kubeconfig.secretName`.
- **A public application path returns the wrong service:** ensure every public host has the full route set; a fallback `/` route cannot replace more-specific routes such as `/api`.
- **A hostname is rejected as RFC 1123:** replace angle-bracket examples and other placeholders before installation.
- **A manual Job already exists:** delete it or use a unique Job name.
