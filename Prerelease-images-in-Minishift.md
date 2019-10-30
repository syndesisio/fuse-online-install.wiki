# Testing pre-release images on Minishift

```
eval $(minishift docker-env)
```

```
oc login -u admin -p admin
docker login -u admin -p $(oc whoami -t) $(minishift openshift registry)
```


## add insecure registries (requires clean setup)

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
perl import_images.pl --registry 172.30.1.1:5000
```

Once the images are imported, you can proceed with the regular setup