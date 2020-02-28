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

```
- name: SERVER_IMAGE
              value: >-
                                <REGISTRY/PATH/NAME:TAG>
            - name: UI_IMAGE
              value: >-
                                <REGISTRY/PATH/NAME:TAG>
            - name: META_IMAGE
              value: >-
                                <REGISTRY/PATH/NAME:TAG>
            - name: S2I_IMAGE
              value: >-
                                <REGISTRY/PATH/NAME:TAG>
            - name: PSQL_EXPORTER_IMAGE
              value: >-
                                <REGISTRY/PATH/NAME:TAG>
            - name: DV_IMAGE
              value: >-
                <REGISTRY/PATH/NAME:TAG>
```

## Importing the operator image

It might be needed to import the operator image manually:

```
docker pull <REGISTRY/PATH/OPERATOR_IMAGE:TAG>
docker tag <REGISTRY/PATH/OPERATOR_IMAGE:TAG> $(minishift openshift registry)/<PROJECT>/syndesis-operator:<VERSION>
docker push $(minishift openshift registry)/<PROJECT>/syndesis-operator:<VERSION>
