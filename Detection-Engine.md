# Ruleset

Sets and gets rules for detection.

## Starting the Ruleset service

![Quay Latest Tag](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fquay.io%2Fapi%2Fv1%2Frepository%2Fherringbone%2Fdetectionengine-ruleset%2Ftag%2F%3Flimit%3D1%26onlyActiveTags%3Dtrue&label=quay.io%2Fherringbone%2Fdetectionengine--ruleset&query=%24.tags%5B0%5D.name&color=0a7cff&cacheSeconds=300) ← *Auto updated to most recent version*

Using the image in the banner above to start the service:

```bash
docker run -p 7002:7002 <ruleset_image>:<tag>
```

For Kubernetes distributions using Argo the manifests in the kustomization directory: 
https://github.com/herringbonedev/Herringbone/tree/main/kustomize/detectionengine_ruleset


# Detector