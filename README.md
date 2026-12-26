# docs.ricearaul.com

Documentation site built with [VitePress](https://vitepress.dev/).

## Development

```bash
npm install
npm run docs:dev
```

## Build

```bash
npm run docs:build
```

## Deployment

The site is containerized with Docker and deployed to Kubernetes via ArgoCD.

### Docker

```bash
docker build -t zot.inf.lan/docs-ricearaul-com/docs.ricearaul.com:<tag> .
docker push zot.inf.lan/docs-ricearaul-com/docs.ricearaul.com:<tag>
```

### Helm (manual first deploy)

```bash
helm install docs-ricearaul ./chart --namespace docs-ricearaul-com --create-namespace
```

### CI/CD

On push to `main`, Woodpecker (`.woodpecker/deploy.yaml`) builds the image, pushes it to the private registry `zot.inf.lan`, then updates the image tag in `chart/values.yaml`. ArgoCD detects the change and syncs the deployment automatically.
