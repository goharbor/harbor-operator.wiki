# Test dimensions：

|     epic       | story                                                   | developer     | tester |  done    | comment  | 
|----------------|---------------------------------------------------------|---------------|--------|----------|----------|
| Update Harbor  | I can upgrade from v1.1 to 1.2 with full_stack.yaml     |               |
| Update Harbor  | I can upgrade from v1.1 to 1.2 with standard_stack.yaml |               |
| Update Harbor  | I can upgrade from v1.1 to 1.2 with helm                |               |
| Update Harbor  | Check new tracing function                              | hweiwei       |
| Update Spec    | all works fine if add / remove trivy component          | cndoit18      |
| Update Spec    | all works fine if add / remove notary component         | cndoit18      |
| Update Spec    | all works fine if add / remove chartmusuem component    | cndoit18      |
| Update Spec    | all works fine if enable / disable internal tls         | cndoit18      |
| Update Spec    | all works fine if change admin password                 |               |
| Update Spec    | all works fine if change minio storage redirect         | bitsf         |
| Update Spec    | all works fine if change s3 storage redirect            | bitsf         |
| Update Spec    | it is not allowed to change cache kind                  | cndoit18      |
| Update Spec    | it is not allowed to change storage kind                | cndoit18      |
| Update Spec    | it is not allowed to change database kind               | cndoit18      |
| Update Spec    | all works fine if enable / disable portal               | sguyennet     |
| Storage Driver | use azure storage as backend                            | soulseen      |
| Storage Driver | use google storage as backend                           | soulseen      |
| Ingress        | add / remove annotations                                | bitsf         |
| Ingress        | change ingress class                                    | wangcanfengxs |
| Day 2          | check day 2 configuration                               | chlins        |
| Day 2          | check day 2 other function                              | lubronzhan    |


## References

Useful documents such as installation, CRD spec, and [tutorial](https://github.com/goharbor/harbor-operator/blob/master/docs/tutorial.md) are listed [here](https://github.com/goharbor/harbor-operator#documentation).

For more guidelines, check the [README](https://github.com/goharbor/harbor-operator/blob/master/README.md) document.