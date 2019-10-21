```
apiVersion: extensions/v1beta1
kind: PodSecurityPolicy
metadata:
  name: rabbitmq-instance
  annotations:
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: 'docker/default,runtime/default'
    apparmor.security.beta.kubernetes.io/allowedProfileNames: 'runtime/default'
    seccomp.security.alpha.kubernetes.io/defaultProfileName:  'runtime/default'
    apparmor.security.beta.kubernetes.io/defaultProfileName:  'runtime/default'
spec:
  allowPrivilegeEscalation: false
  fsGroup:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  requiredDropCapabilities:
  - ALL
  # TODO change rabbitmq instance deployment to run as non root
  runAsUser:
    rule: RunAsAny
  seLinux:
    rule: RunAsAny
  supplementalGroups:
    ranges:
    - max: 65535
      min: 1
    rule: MustRunAs
  volumes:
  - secret
  - configMap
  - persistentVolumeClaim
  - emptyDir
---
# This should get created once at operator installation time.
# Then we can create a clusterrolebinding
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: rabbitmq-instance-psp
rules:
- apiGroups:
  - extensions
  resourceNames:
  - rabbitmq-instance
  resources:
  - podsecuritypolicies
  verbs:
  - use
---
# This clusterrolebinding needs to be created at rabbitmq instance
# creation time.
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: rabbitmq-instance-psp
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: rabbitmq-instance-psp
subjects:
- kind: ServiceAccount
  name: "rabbitmqcluster-sample-rabbitmq-server"
  namespace: "pivotal-rabbitmq-system"
```