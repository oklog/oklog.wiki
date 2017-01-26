For the time being, these integrations assume a separate OK Log installation running outside of the system or cluster in question.

# Docker

[logspout](https://github.com/gliderlabs/logspout) provides a quick and easy way to forward all Docker logs on a given host to an OK Log ingester.

```sh
$ docker run --volume=/var/run/docker.sock:/var/run/docker.sock \
    gliderlabs/logspout raw+tcp://ingest.mycorp.co:7651
```

You can use a simple Docker run command to generate some test logs.

```sh
$ docker run -d --rm ubuntu:latest sh -c 'while true; do date; sleep 1; done'
```

# Kubernetes

logspout also works well when deployed as a DaemonSet. Here's a sample manifest that captures all cluster (system) and application (user pod) logs, and forwards them to an OK Log ingester.

```yaml
apiVersion: extensions/v1beta1
kind: DaemonSet
metadata:
  name: logspout
spec:
  template:
    metadata:
      labels:
        name: logspout
    spec:
      hostPID: true
      hostIPC: true
      hostNetwork: true
      containers:
        - resources:
            requests:
              cpu: 0.15
          securityContext:
            privileged: true
          env:
            - name: ROUTE_URIS
              value: raw+tcp://ingest.mycorp.co:7651
          image: gliderlabs/logspout
          name: logspout
          volumeMounts:
            - name: log
              mountPath: /var/run/docker.sock
      volumes:
        - name: log
          hostPath:
              path: /var/run/docker.sock
```

You can use [counter-pod.yaml](https://kubernetes.io/docs/user-guide/logging/overview/) manifest to generate some test logs.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: counter
spec:
  containers:
  - name: count
    image: ubuntu:14.04
    args: [bash, -c, 
           'for ((i = 0; ; i++)); do echo "$i: $(date)"; sleep 1; done']
```