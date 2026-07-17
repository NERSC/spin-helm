# Spin ACME Helm chart

`spin-acme` obtains and renews TLS certificates with the ACME HTTP-01 challenge on the NERSC Spin platform. It is designed to be installed as a subchart of an application Helm chart.

During certificate issuance, the chart runs a CronJob whose Pod starts a temporary HTTP server. A stable solver Service selects that Pod and exposes the challenge files created by `acme.sh`. The parent chart owns the application Ingress and routes only `/.well-known/acme-challenge/` to the solver Service. All other traffic continues to use the application Service.

The solver Service normally has no endpoints between CronJob runs. This is expected: an endpoint exists only while a certificate issuance or renewal Job is running.

## Parent chart requirements

The parent chart must provide all of the following:

1. A Kubernetes Ingress for every public hostname in `tls-acme.externalHosts`.
2. A `Prefix` route for `/.well-known/acme-challenge/` on every external hostname, pointing to the solver Service and port.
3. The normal application route, usually `/`, pointing to the application Service.
4. A TLS entry that references the same Secret name configured for the ACME subchart.
5. Public DNS records for every external hostname, resolving to the Spin Ingress endpoint.
6. Unauthenticated HTTP access to the ACME challenge path from the public internet.
7. A kubeconfig Secret in the release namespace. The credentials must be allowed to create and update the TLS Secret in that namespace.
8. Spin-compatible Pod security settings, including a valid NERSC UID and GID when required by the namespace policy.

The parent chart and the ACME subchart must be installed in the same namespace. Internal Spin hostnames may remain in the parent Ingress for application access, but should not be added to `externalHosts` unless they are valid public ACME names.

## Add the dependency

Add `spin-acme` to the parent chart's `Chart.yaml`. An alias makes the values and subchart context available as `tls-acme`:

```yaml
dependencies:
  - name: spin-acme
    alias: tls-acme
    version: 0.2.0
    repository: file://../tls-acme
    condition: tls-acme.enabled
```

Adjust `repository` for the location from which the chart is packaged or published. Then update the parent chart dependencies:

```bash
helm dependency update ./path-to-parent-chart
```

## Configure the parent values

Configure the subchart under its alias in the parent chart's `values.yaml`:

```yaml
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
    # An empty value defaults to <release-name>-tls.
    secretName: ""

  acme:
    # Use letsencrypt_test while validating a new integration.
    # Change this to letsencrypt for production certificates.
    server: letsencrypt_test
    webRoot: /tmp/acme-webroot

  cronJob:
    schedule: "5 12 1 */2 *"
```

`externalHosts` must contain at least one hostname and `email` must be non-empty. The chart fails template rendering when either requirement is not met.

## Create the kubeconfig Secret

Create the Secret before installing the parent chart. With the default `kubeconfig.secretName`, the Secret must contain a key named `kubeconfig`:

```bash
kubectl -n <namespace> create secret generic kubeconfig \
  --from-file=kubeconfig=<path-to-kubeconfig>
```

The mounted kubeconfig credentials are used only to create or update the certificate Secret in the release namespace. Do not commit kubeconfig files or credentials to the chart.

## Configure the parent Ingress

The following fragment shows the relevant parent template logic. It assumes the dependency alias is `tls-acme` and the parent template has already calculated its application Service name and port.

```gotemplate
{{- $tlsAcme := index .Values "tls-acme" -}}
{{- if $tlsAcme.enabled -}}
{{- $tlsAcmeChart := index .Subcharts "tls-acme" -}}
{{- $tlsSecretName := default (printf "%s-tls" .Release.Name) $tlsAcme.cert.secretName -}}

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
        - path: /
          pathType: Prefix
          backend:
            service:
              name: {{ $appServiceName }}
              port:
                number: {{ $appServicePort }}
  {{- end }}
{{- end }}
```

In a complete Ingress manifest, `tls` and `rules` belong under `spec`. If the parent chart also exposes an internal Spin hostname, add a separate application rule for that hostname. The internal rule does not need an ACME solver path unless it is included in `externalHosts`.

## Install and validate

Lint and render the parent chart before installation:

```bash
helm lint ./path-to-parent-chart
helm template <release-name> ./path-to-parent-chart \
  --namespace <namespace>
```

Install or upgrade the parent release:

```bash
helm upgrade --install <release-name> ./path-to-parent-chart \
  --namespace <namespace> \
  --render-subchart-notes
```

Helm does not display dependency notes by default. Use `--render-subchart-notes` when installing or upgrading the parent chart to print the ACME resource names and initial certificate commands.

The chart initially creates a self-signed TLS Secret so that the parent Ingress can reference a valid Secret before the first ACME run. Trigger the CronJob once after installation to obtain the initial ACME certificate:

```bash
kubectl -n <namespace> create job \
  --from=cronjob/<release-name>-tls-acme-cron \
  <release-name>-tls-acme-initial
```

Watch the Job and inspect its logs:

```bash
kubectl -n <namespace> get pods --watch
kubectl -n <namespace> logs job/<release-name>-tls-acme-initial
```

While the Job is running, the solver Service should have an endpoint:

```bash
kubectl -n <namespace> get endpoints \
  <release-name>-tls-acme-solver
```

After a successful run, inspect the TLS Secret and verify that the public hosts serve the issued certificate:

```bash
kubectl -n <namespace> get secret <release-name>-tls
```

If a custom `tls-acme.cert.secretName` is configured, use that name instead of `<release-name>-tls`.

The resource names above assume the dependency alias is `tls-acme`, as shown in this README. Helm uses the alias as the subchart name, so the generated resources are `<release-name>-tls-acme-cron` and `<release-name>-tls-acme-solver`. A different alias produces different resource names.

## Uninstall and certificate Secret lifecycle

Uninstall the parent release with:

```bash
helm uninstall <release-name> --namespace <namespace>
```

The TLS certificate Secret is intentionally not deleted by `helm uninstall`. The chart creates the initial Secret as a `pre-install` Helm hook, and hook resources are not managed as ordinary release resources. Its `before-hook-creation` delete policy replaces an existing hook Secret before a future installation, but does not delete the Secret during uninstall. Keeping the Secret prevents an uninstall or reinstall workflow from immediately discarding an issued private key and certificate.

If the certificate is no longer required, delete it explicitly after uninstalling the parent release:

```bash
kubectl -n <namespace> delete secret <release-name>-tls
```

If `tls-acme.cert.secretName` was set, delete that custom Secret name instead. Confirm that no other Ingress or workload uses the Secret before deleting it.

## Troubleshooting

- A solver Service with no endpoints is normal when no issuance Job is running. If it has no endpoint during a Job, compare the Service selector with the CronJob Pod labels.
- An HTTP-01 validation failure usually means DNS does not resolve to the Ingress, the challenge path is missing for one of the external hosts, or middleware is intercepting the path.
- A successful certificate request that does not change the certificate served by the Ingress usually indicates that the parent Ingress and the CronJob use different TLS Secret names.
- Use `letsencrypt_test` while debugging to avoid production rate limits, then change `acme.server` to `letsencrypt`.
- Confirm that the kubeconfig Secret exists, contains the expected file, and grants permission to update Secrets in the release namespace.

## Developer notes: changes since 0.1.0

This release replaces the two operating modes from version 0.1.0 with one subchart-oriented workflow. It is a breaking change for existing standalone installations.

- Removed the `case1` workflow that wrote challenge files into an existing application's shared webroot.
- Removed the `case2` workflow that deployed a persistent dummy web server and temporarily replaced the application Ingress.
- Removed the ACME-owned Ingress, web server Deployment, webroot PVC, and all `useCase` and `webServer` configuration.
- Removed `prepare-values.py`, `prepare-values.yaml.example`, `values_template.yaml`, and `values.yaml.example`. Configuration is now supplied directly by the parent chart.
- Added `externalHosts` as the certificate hostname interface. It replaces `ingress.userDomains` and contains only public names requested from the ACME server.
- Added a stable solver Service that selects the temporary CronJob Pod while certificate issuance is running.
- Changed the CronJob to run `/opt/get_cert.sh`, which starts its own temporary HTTP server and no longer mutates the parent Ingress.
- Added explicit HTTP port, ACME webroot, and ACME server configuration for the certificate Job.
- Standardized the default TLS Secret name as `<release-name>-tls`; the parent Ingress and ACME CronJob must use the same name.
- Moved responsibility for application routing, the ACME challenge path, external host rules, and TLS configuration to the parent chart.

To migrate from 0.1.0, remove the old case-specific values, add this chart as a dependency, configure `tls-acme.externalHosts`, and add the solver path to the parent Ingress before triggering the first certificate Job.
