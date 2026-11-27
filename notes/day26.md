# Day 26 - Kubernetes Secrets

Date: 27 Nov 2026

## What a Secret is

A Secret holds sensitive values like passwords. It looks almost the same as a ConfigMap. The kind is Secret, and the values are stored as base64.

Base64 is NOT encryption. There is no key. Anyone who can read the Secret can decode it in one command. So the real protection is who is allowed to read Secrets, not how the value looks.

Why use a Secret then:

- The password lives in one place, not copied into every pod file.
- Access to Secrets can be controlled.
- Pod YAML can go to GitHub without the password inside it.

## Create a Secret

Run on the controller EC2:

```bash
kubectl create namespace secret-ns
kubectl create secret generic my-secret --from-literal=password=Pass123 -n secret-ns
kubectl get secret -n secret-ns
```

- generic = plain key-value Secret (type Opaque)
- --from-literal = value typed in the command, as key=value
- -n = namespace

## See the stored value and decode it

```bash
kubectl get secret my-secret -n secret-ns -o yaml
echo "<string from data>" | base64 -d
```

- -o means output format, -o yaml shows the full object
- The string under data is base64 (equals signs at the end are padding)
- base64 -d decodes it back to Pass123

## Method 1: environment variable

File pod.yml:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
  namespace: secret-ns
spec:
  containers:
  - name: app
    image: nginx
    env:
    - name: MY_PASSWORD
      valueFrom:
        secretKeyRef:
          name: my-secret
          key: password
```

Run and check:

```bash
kubectl apply -f pod.yml
kubectl get pods -n secret-ns
kubectl exec secret-pod -n secret-ns -- printenv MY_PASSWORD
```

Result: printed Pass123. Variable names are case sensitive. I typed my\_password first and got exit code 1.

## Method 2: volume

File volume-pod.yml:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-pod
  namespace: secret-ns
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secret
  volumes:
  - name: secret-vol
    secret:
      secretName: my-secret
```

Run and check:

```bash
kubectl apply -f volume-pod.yml
kubectl exec volume-pod -n secret-ns -- ls /etc/secret
kubectl exec volume-pod -n secret-ns -- cat /etc/secret/password
```

Result: one file per key. The file password held Pass123 as plain text, already decoded.

The volume name under volumeMounts must match the volume name under volumes. The names themselves are my choice.

## ConfigMap vs Secret in a pod file

|  | ConfigMap | Secret |
| --- | --- | --- |
| Env variable | configMapKeyRef | secretKeyRef |
| Volume type | configMap | secret |
| Name key in volume | name | secretName |
| Stores | normal settings, plain text | sensitive values, base64 |

Everything else in the pod file is the same.

## Cleanup

```bash
kubectl delete namespace secret-ns
```

Deleting a namespace deletes the pod and the Secret inside it. pod.yml and volume-pod.yml stay on the controller as examples.

## Slips to watch

- Two equals signs in a row after --from-literal gave: invalid literal source, expected key=value. The flag is --from-literal=password=Pass123, one equals in each place.
- Misspelled namespace (secrect). A namespace cannot be renamed. Delete it and create it again.
- A space after -- in kubectl exec, then printenv with no dash in front.
- Class did not cover Secrets today. Teacher only said it is the same as ConfigMap. I learned it by hand in a voice call.
