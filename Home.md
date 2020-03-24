In order to use multi-arch easily, I build the following binary files:

* linux/amd64
* linux/arm64

You can do it by the following commands:

```
echo "build linux amd64"
CGOENABLE=1 GOOS=linux GOARCH=amd64 go build -o kustomize
tar czvf kustomize_v3.3.0_linux_amd64.tar.gz kustomize

echo "build linux arm64"
CGOENABLE=1 GOOS=linux GOARCH=arm64 go build -o kustomize
tar czvf kustomize_v3.3.0_linux_arm64.tar.gz kustomize
```

then upload the binary files by manual.