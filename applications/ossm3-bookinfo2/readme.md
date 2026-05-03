# check keycloak scope

oc patch argocd openshift-gitops \
  -n openshift-gitops \
  --type=merge \
  -p '{
    "spec": {
      "rbac": {
        "defaultPolicy": "role:readonly",
        "policy": "g, admin, role:admin\ng, system:cluster-admins, role:admin",
        "scopes": "[preferred_username, groups]"
      }
    }
  }'