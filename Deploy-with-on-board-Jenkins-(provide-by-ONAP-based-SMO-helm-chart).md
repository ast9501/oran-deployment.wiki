# Deploy with on-board Jenkins (provide by ONAP-based SMO helm chart)
In ONAP-based SMO repo provides script to install Jenkins, in this article we will use it to finish our automatically deployment on SMO.

## Pre-requirement
You need to install Jenkins using ONAP-based SMO script first. See more at [here].

## Bind Cluster Rule to tests(namespace):default Service Account
We have test the CI/CD workflow installed on ONAP-based SMO Jenkins server, but there are several problems on it.
The first one is, the Jenkins runner (pod) will use `tests:default` (namespeace default service account) as service account to list/create/watch several cluster resource. By default the "default" service account didn't have the privileged to access several resources (for example, CRDs), so we need to define new cluster role binding to bind `cluster-admin` cluster rule to `tests:default` service account.

```=yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: jenkins-cicd-cluster-admin
subjects:
- kind: ServiceAccount
  name: default
  namespace: tests # The namespace that jenkins was installed
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```