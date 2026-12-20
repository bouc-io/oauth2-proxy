# OAuth2-Proxy Installation and Configuration


## The chart

`oauth2-proxy-chart` is an umbrella over two official charts, with no templates of its own:

| Dependency | Chart | What it runs |
|---|---|---|
| `oauth2-proxy` | [oauth2-proxy/manifests](https://github.com/oauth2-proxy/manifests) | `quay.io/oauth2-proxy/oauth2-proxy` |
| `valkey` | [valkey-io/valkey-helm](https://github.com/valkey-io/valkey-helm) | `docker.io/valkey/valkey`, the session store |

Chart versions are pinned in `Chart.yaml`; images follow each chart's default unless the values
files override them.

It replaced the Bitnami `oauth2-proxy` chart and its bundled Bitnami Redis (deprecated,
no security updates). Values are nested under the dependency they configure
(`oauth2-proxy:` and `valkey:`). `base.values.yaml` holds everything shared and explains
how the two are wired together by fixed names; `lcl.values.yaml` and `snbx.values.yaml`
hold the two oauth2-proxy config files for each environment:

- **alpha config** (`oauth2-proxy.alphaConfig.configData`): the provider, the single
  static upstream and the injected response headers. The chart renders it into the
  Secret `oauth2-proxy-rel-alpha` and passes `--alpha-config`.
- **legacy file** (`oauth2-proxy.config.configFile`, `oauth2_proxy.cfg`): cookie,
  session, CSRF, `api_routes` and logging options, passed with `--config`.

The two must not overlap. oauth2-proxy refuses to start if the legacy file still sets a
key that alpha config took over; the header of `lcl.values.yaml` lists those keys. The
client id and secret come from the chart's env vars only through the
`${OAUTH2_PROXY_CLIENT_ID}` / `${OAUTH2_PROXY_CLIENT_SECRET}` references in the alpha
config, written `$${...}` in the files so that Flux leaves them alone.

On the cluster, FluxCD installs it from the `boucio-charts` OCI registry as release
`oauth2-proxy-rel` (the Service name Istio's ext-authz provider and the gateway routes
use), with these values files delivered through the `clusters/components/oauth2-proxy`
submodule. CI publishes the chart on the default branch (`build` + `publish-oci`).

Since Phase 14 the proxy is **check-only**: it answers Istio ext-authz checks (for
`admin.<domain>`, and for `api.<domain>` calls that bring no bearer) with the session's
access token in `Authorization`, which Istio copies onto the request, and it serves the
login endpoints (`/oauth2/*`). It proxies nothing: Istio routes `api.<domain>` to the
backends itself, so API paths are registered in the api VirtualService only.

`valkey.enabled: false` turns the bundled store off, for an external one such as GCP
Memorystore; that path is not wired yet.

## Secrets

Neither Secret is created by this chart:

- `oauthproxy-client-secret` (keys `client-id`, `client-secret`, `cookie-secret`) is
  written by the Keycloak chart's sync Job.
- `oauth2-proxy-redis-secret` (key `redis-password`) is delivered by External Secrets:
  the `boucio-oauth2-proxy-redis-secret` ExternalSecret in
  `infrastructure/external-secrets/externalsecrets/infra/<env>/`. Set the source value
  `boucio-oauth2proxy-redis-password` once: on local in the gitignored
  `boucio-local-external-credentials.yaml`, on sandbox in GCP Secret Manager. See
  `infrastructure/external-secrets/README.md`. Valkey uses it for its `default` ACL user
  and oauth2-proxy sends it as `OAUTH2_PROXY_REDIS_PASSWORD`.

The gitignored `oauth2proxy-client-secret.yaml` and `redis-credentials-secret.yaml` in
this folder are the pre-ESO manual path. `.helmignore` keeps them out of the package.

## Manual install (outside GitOps)

1. Create the namespace with Istio enabled:
```shell
kubectl apply -f namespace.yaml
```

2. Make sure both Secrets above exist in the `oauth2-proxy` namespace. For a standalone
   install without External Secrets:
```shell
kubectl create secret generic oauth2-proxy-redis-secret \
  --from-literal='redis-password=<YOUR-REDIS-PASSWORD>' \
  -n oauth2-proxy
```

3. Fetch the dependencies and install. The values files contain the Flux variable
   `CLUSTER_DOMAIN`, which must be replaced first, and the escaped `$${` references,
   which must become `${` (Flux does both on the cluster):
```shell
helm dependency update
helm upgrade --install oauth2-proxy-rel . -n oauth2-proxy \
  -f base.values.yaml -f lcl.values.yaml     # or snbx.values.yaml
```

## Troubleshooting: OIDC discovery fails at startup

If the pod exits with `Failed to initialise OAuth2 Proxy ... failed to discover OIDC
configuration`, oauth2-proxy could not reach `oidc_issuer_url`
(`https://sso.<domain>/realms/users`). On the local cluster that host resolves through the
CoreDNS rewrite in `infrastructure/istio/local/coredns-patch.yaml`, which sends `sso.*` to
the Istio ingress gateway. Check, in order:

1. The rewrite is still in the live `coredns` ConfigMap (a kubeadm upgrade can revert it):
```shell
kubectl get configmap coredns -n kube-system -o yaml | grep 'rewrite name'
```

2. The ingress gateway is up and Keycloak answers the discovery URL:
```shell
kubectl get pods -n istio-system -l istio=ingressgateway
curl -sk -o /dev/null -w '%{http_code}\n' https://sso.<domain>/realms/users/.well-known/openid-configuration
```

The certificate on `sso.<domain>` is self-signed on local and sandbox, which is why the
config sets `ssl_insecure_skip_verify = true`.



# References

1. https://aaronparecki.com/oauth-2-simplified/
2. https://github.com/oauth2-proxy/manifests/tree/main/helm/oauth2-proxy
3. https://medium.com/@senthilrch/api-access-control-using-istio-ingress-gateway-44be659a087e
4. https://medium.com/@senthilrch/api-authentication-using-istio-ingress-gateway-oauth2-proxy-and-keycloak-a980c996c259
5. https://medium.com/@senthilrch/api-authentication-using-istio-ingress-gateway-oauth2-proxy-and-keycloak-part-2-of-2-dbb3fb9cd0d0
6. https://oauth2-proxy.github.io/oauth2-proxy/docs/configuration/oauth_provider#keycloak-oidc-auth-provider
7. https://github.com/valkey-io/valkey-helm

 

## License

[Elastic License 2.0](./LICENSE) — source-available; not OSI open source.
