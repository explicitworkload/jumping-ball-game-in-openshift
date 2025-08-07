# In your OpenShift project/namespace:
oc apply -f openshift-jumping-ball-runner.yaml

# (Optional) Replace the placeholder HTML with your real file later:
oc create configmap jumping-ball-runner-html \
  --from-file=index.html=./index.html -o yaml --dry-run=client | oc apply -f -
