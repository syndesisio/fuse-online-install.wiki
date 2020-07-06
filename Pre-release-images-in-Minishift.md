# Testing pre-release images on Minishift

```
eval $(minishift docker-env)
```

```
oc login -u admin -p admin
docker login -u admin -p $(oc whoami -t) $(minishift openshift registry)
```


## Add insecure registries (requires clean setup)

This step only needs to be done once.

```
minishift delete
minishift start --insecure-registry registry-proxy.engineering.redhat.com
```

Verify with:

```
minishift ssh -- docker info
```

# Import images manually

```
cd utils
perl import_images.pl --registry $(minishift openshift registry) --repository <project name>
```

Once the images are imported, you can proceed with the regular setup

## Overriding image location in pre-release operator builds

The operator `config.yaml` points to the final target location of operand images (registry.redhat.io). If you want to test a pre-released operator image, you need to override the images using ENV vars on the operator deplyment config:

Since 7.7:

```
- name: RELATED_IMAGE_SERVER
  value: <REGISTRY/PATH/NAME:TAG>
- name: RELATED_IMAGE_UI
  value: <REGISTRY/PATH/NAME:TAG>
- name: RELATED_IMAGE_META
  value: <REGISTRY/PATH/NAME:TAG>
- name: RELATED_IMAGE_S2I
  value: <REGISTRY/PATH/NAME:TAG>
- name: RELATED_IMAGE_PSQL_EXPORTER
  value: <REGISTRY/PATH/NAME:TAG>
- name: RELATED_IMAGE_DV
  value: <REGISTRY/PATH/NAME:TAG>
```

See also https://github.com/syndesisio/syndesis/blob/master/install/operator/pkg/syndesis/configuration/configuration.go#L635-L665

## Importing the operator image

It might be needed to import the operator image manually:

```
docker pull <REGISTRY/PATH/OPERATOR_IMAGE:TAG>
docker tag <REGISTRY/PATH/OPERATOR_IMAGE:TAG> $(minishift openshift registry)/<PROJECT>/syndesis-operator:<VERSION>
docker push $(minishift openshift registry)/<PROJECT>/syndesis-operator:<VERSION>
