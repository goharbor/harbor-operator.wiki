# Test dimensions：

|     epic       | story                                                   | developer  | tester |  done    | comment  | 
|----------------|---------------------------------------------------------|------------|--------|----------|----------|
| Update Harbor  | I can upgrade from v1.1 to 1.2 with full_stack.yaml     |
| Update Harbor  | I can upgrade from v1.1 to 1.2 with standard_stack.yaml | 
| Update Harbor  | I can upgrade from v1.1 to 1.2 with helm                | 
| Update Harbor  | Check new tracing function                              | 
| Update Spec    | all works fine if add / remove trivy component          |
| Update Spec    | all works fine if add / remove notary component         |
| Update Spec    | all works fine if add / remove chartmusuem component    |
| Update Spec    | all works fine if enable / disable internal tls         |
| Update Spec    | all works fine if change admin password                 |
| Update Spec    | all works fine if change minio storage redirect         |
| Update Spec    | all works fine if change s3 storage redirect            |
| Update Spec    | it is not allowed to change cache kind                  |
| Update Spec    | it is not allowed to change storage kind                |
| Update Spec    | it is not allowed to change database kind               |
| Update Spec    | all works fine if enable / disable portal               |
| Storage Driver | use azure storage as backend                            |
| Storage Driver | use google storage as backend                           |
| Ingress        | add / remove annotations                                |
| Ingress        | change ingress class                                    |
| Day 2          | check day 2 configuration                               |
| Day 2          | check day 2 other function                              | 


## References

Useful documents such as installation, CRD spec, and [tutorial](https://github.com/goharbor/harbor-operator/blob/master/docs/tutorial.md) are listed [here](https://github.com/goharbor/harbor-operator#documentation).

For more guidelines, check the [README](https://github.com/goharbor/harbor-operator/blob/master/README.md) document.