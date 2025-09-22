# Kubernetes Local Labs – Tickable Checklist


## 1. Local K8s – Foundations

- [ ] **P1-01** — Install prerequisites (Docker, kubectl, k3d, Helm)

  - Commands/Hints:
    - - Docker Desktop / Docker Engine
    - - kubectl: https://kubernetes.io/docs/tasks/tools/
    - - k3d: https://k3d.io/
    - - Helm: https://helm.sh/docs/intro/install/
  - Acceptance: All four CLIs installed; `docker --version`, `kubectl version --client`, `k3d version`, `helm version` succeed.
  - Evidence: Screenshot/terminal output of version commands
  - Est. Time: 30 min
  - Tags: setup

- [ ] **P1-02** — Create a local cluster with k3d

  - Commands/Hints:
    - k3d cluster create dev           --servers 1 --agents 2           --port 80:80@loadbalancer --port 443:443@loadbalancer
  - Acceptance: Cluster 'dev' created; `kubectl get nodes` shows 3 Ready nodes.
  - Evidence: `kubectl get nodes` output
  - Est. Time: 5 min
  - Tags: k3d,cluster

- [ ] **P1-03** — Verify cluster health

  - Commands/Hints:
    - kubectl cluster-info
    - kubectl get pods -A
  - Acceptance: Core namespaces running; no CrashLoopBackOff in kube-system.
  - Evidence: `kubectl get pods -A`
  - Est. Time: 5 min
  - Tags: kubectl,health

- [ ] **P1-04** — Create a working namespace

  - Commands/Hints:
    - kubectl create ns demo
    - kubectl config set-context --current --namespace=demo
  - Acceptance: Namespace 'demo' exists and is current context namespace.
  - Evidence: `kubectl config view --minify`
  - Est. Time: 3 min
  - Tags: namespace

- [ ] **P1-05** — Deploy a basic NGINX Deployment

  - Commands/Hints:
    - kubectl create deploy web --image=nginx:1.25
    - kubectl get deploy,rs,pods
  - Acceptance: 1 pod running for Deployment 'web'.
  - Evidence: `kubectl get deploy,po`
  - Est. Time: 5 min
  - Tags: deployment,nginx

- [ ] **P1-06** — Scale the Deployment to 3 replicas

  - Commands/Hints:
    - kubectl scale deploy web --replicas=3
    - kubectl rollout status deploy/web
  - Acceptance: 3 pods Running for 'web'.
  - Evidence: `kubectl get po -l app=web`
  - Est. Time: 4 min
  - Tags: scaling

- [ ] **P1-07** — Expose the app via a ClusterIP Service

  - Commands/Hints:
    - kubectl expose deploy web --port=80 --target-port=80 --type=ClusterIP
    - kubectl get svc
  - Acceptance: Service 'web' created with ClusterIP.
  - Evidence: `kubectl get svc web -o wide`
  - Est. Time: 3 min
  - Tags: service

- [ ] **P1-08** — Create an Ingress to route traffic

  - Commands/Hints:
    - kubectl apply -f - <<'YAML'
    - apiVersion: networking.k8s.io/v1
    - kind: Ingress
    - metadata:
    -   name: web
    -   annotations:
    -     kubernetes.io/ingress.class: traefik
    - spec:
    -   rules:
    -   - host: web.local
    -     http:
    -       paths:
    -       - path: /
    -         pathType: Prefix
    -         backend:
    -           service:
    -             name: web
    -             port:
    -               number: 80
    - YAML
    - # Test with host header:
    - curl -H "Host: web.local" http://127.0.0.1/
  - Acceptance: `curl` returns NGINX default page via Ingress.
  - Evidence: curl output / screenshot
  - Est. Time: 8 min
  - Tags: ingress,traefik

- [ ] **P1-09** — Pod introspection & troubleshooting

  - Commands/Hints:
    - POD=$(kubectl get po -l app=web -o jsonpath='{.items[0].metadata.name}')
    - kubectl logs $POD | head
    - kubectl exec -it $POD -- sh -lc 'hostname -i && ls -al /usr/share/nginx/html'
  - Acceptance: Able to view logs and exec into a pod.
  - Evidence: Terminal output
  - Est. Time: 8 min
  - Tags: debug,logs,exec

- [ ] **P1-10** — Clean up resources (optional)

  - Commands/Hints:
    - kubectl delete ingress web
    - kubectl delete svc web
    - kubectl delete deploy web
  - Acceptance: No 'web' resources remain in namespace.
  - Evidence: `kubectl get all`
  - Est. Time: 3 min
  - Tags: cleanup


## 2. App Validation (Helm + microservices)

- [ ] **P2-01** — Create a new Helm chart skeleton

  - Commands/Hints:
    - helm create webapp
    - tree webapp | head -n 40
  - Acceptance: Chart directory exists with templates and values.yaml.
  - Evidence: Directory listing
  - Est. Time: 5 min
  - Tags: helm,scaffold

- [ ] **P2-02** — Install the chart with custom values

  - Commands/Hints:
    - cat > values-demo.yaml <<'YAML'
    - replicaCount: 2
    - image:
    -   repository: nginx
    -   tag: "1.25"
    - service:
    -   type: ClusterIP
    -   port: 80
    - YAML
    - helm install webapp ./webapp -f values-demo.yaml -n demo
    - kubectl get all
  - Acceptance: Release 'webapp' deployed; 2 pods Running.
  - Evidence: `helm ls -n demo` and `kubectl get po`
  - Est. Time: 8 min
  - Tags: helm,values

- [ ] **P2-03** — Use `helm template` to validate manifests without a cluster

  - Commands/Hints:
    - helm template webapp ./webapp -f values-demo.yaml > rendered.yaml
    - head rendered.yaml
  - Acceptance: Rendered YAML exists and passes basic `kubectl apply --dry-run=client -f rendered.yaml`.
  - Evidence: rendered.yaml snippet
  - Est. Time: 6 min
  - Tags: helm,template,validation

- [ ] **P2-04** — Add readiness/liveness probes to the chart

  - Commands/Hints:
    - # Edit templates/deployment.yaml to include probes (httpGet / delay / period)
    - # Then upgrade:
    - helm upgrade webapp ./webapp -f values-demo.yaml
    - kubectl describe deploy webapp
  - Acceptance: Deployment shows liveness/readiness probes in spec.
  - Evidence: `kubectl get deploy webapp -o yaml | grep -A5 readinessProbe`
  - Est. Time: 10 min
  - Tags: healthchecks

- [ ] **P2-05** — Rolling upgrade with image tag change

  - Commands/Hints:
    - yq -i '.image.tag = "1.27"' values-demo.yaml  # or edit manually
    - helm upgrade webapp ./webapp -f values-demo.yaml
    - kubectl rollout status deploy/webapp
  - Acceptance: Rollout completes and new pods run tag 1.27.
  - Evidence: `kubectl describe po | grep Image:`
  - Est. Time: 8 min
  - Tags: rollout,upgrade

- [ ] **P2-06** — Service discovery sanity check

  - Commands/Hints:
    - POD=$(kubectl get po -l app.kubernetes.io/name=webapp -o jsonpath='{.items[0].metadata.name}')
    - kubectl exec -it $POD -- sh -lc 'apk add --no-cache curl bind-tools || true;           getent hosts webapp.demo.svc.cluster.local;           for i in $(seq 1 5); do curl -s http://webapp.demo.svc.cluster.local | wc -c; done'
  - Acceptance: DNS resolves service; repeated curls succeed.
  - Evidence: Terminal output
  - Est. Time: 8 min
  - Tags: dns,service-discovery

- [ ] **P2-07** — Simulate load balancing across pods

  - Commands/Hints:
    - kubectl exec -it $POD -- sh -lc 'for i in $(seq 1 10); do curl -s http://webapp | grep -E "Hostname|Server" || date; sleep 0.3; done'
  - Acceptance: Responses originate from multiple pod IPs/hostnames.
  - Evidence: Curl output shows variation
  - Est. Time: 6 min
  - Tags: load-balancing

- [ ] **P2-08** — Add ConfigMap-driven index.html

  - Commands/Hints:
    - kubectl create configmap site --from-literal index.html='Hello from ConfigMap' -n demo
    - # Mount or project via Deployment template; verify served content.
  - Acceptance: NGINX serves content sourced from ConfigMap.
  - Evidence: curl result shows custom text
  - Est. Time: 10 min
  - Tags: configmap,templating

- [ ] **P2-09** — Helm test hook (basic smoke test)

  - Commands/Hints:
    - # Add templates/tests/test-connection.yaml with Helm test pod
    - helm test webapp -n demo
  - Acceptance: `helm test` succeeds.
  - Evidence: Helm test logs
  - Est. Time: 8 min
  - Tags: helm,test

- [ ] **P2-10** — Cleanup Helm release (optional)

  - Commands/Hints:
    - helm uninstall webapp -n demo
  - Acceptance: Release removed; resources deleted.
  - Evidence: `helm ls -n demo` empty
  - Est. Time: 3 min
  - Tags: cleanup


## 3. CI/CD Integration

- [ ] **P3-01** — Create GitHub Actions workflow to start k3d

  - Commands/Hints:
    - mkdir -p .github/workflows
    - cat > .github/workflows/k8s-ci.yaml <<'YAML'
    - name: k8s-ci
    - on: [push, pull_request]
    - jobs:
    -   test:
    -     runs-on: ubuntu-latest
    -     steps:
    -       - uses: actions/checkout@v4
    -       - name: Set up Docker
    -         uses: docker/setup-buildx-action@v3
    -       - name: Install k3d/kubectl/helm
    -         run: |
    -           curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
    -           curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
    -           chmod +x kubectl && sudo mv kubectl /usr/local/bin/
    -           curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
    -       - name: Create cluster
    -         run: k3d cluster create ci --servers 1 --agents 1
    -       - name: Helm install (smoke)
    -         run: |
    -           helm create webapp
    -           helm install webapp ./webapp
    -           kubectl get pods -A
    -       - name: Clean up
    -         if: always()
    -         run: k3d cluster delete ci
    - YAML
  - Acceptance: Workflow file committed; visible in Actions tab.
  - Evidence: Screenshot of Actions run
  - Est. Time: 20 min
  - Tags: github-actions,k3d,helm

- [ ] **P3-02** — Add smoke test to verify Service readiness

  - Commands/Hints:
    - # In workflow, add step:
    - kubectl rollout status deploy/webapp --timeout=120s
    - kubectl run curl --image=curlimages/curl --rm -it --restart=Never --           sh -lc 'for i in $(seq 1 3); do curl -s http://webapp:80 >/dev/null && echo OK || exit 1; done'
  - Acceptance: Action passes only when Service responds 200.
  - Evidence: Actions logs showing OK
  - Est. Time: 10 min
  - Tags: smoke-test

- [ ] **P3-03** — Upload kubectl diagnostics as CI artifact

  - Commands/Hints:
    - # Add step to dump diagnostics to files and upload using actions/upload-artifact
    - kubectl get all -A -o wide > k8s_all.txt
    - kubectl describe deploy webapp > deploy.txt
  - Acceptance: Artifacts downloadable from run summary.
  - Evidence: Artifact files present
  - Est. Time: 8 min
  - Tags: diagnostics,artifacts

- [ ] **P3-04** — Tear down cluster reliably in CI

  - Commands/Hints:
    - # Ensure 'Clean up' step runs with 'if: always()' in workflow.
  - Acceptance: Cluster always deleted even on failures.
  - Evidence: Actions logs show deletion
  - Est. Time: 3 min
  - Tags: cleanup,ci

- [ ] **P3-05** — (Alternative) GitLab CI job to run k3d

  - Commands/Hints:
    - cat > .gitlab-ci.yml <<'YAML'
    - stages: [test]
    - k8s-ci:
    -   stage: test
    -   image: docker:26
    -   services:
    -     - docker:26-dind
    -   variables:
    -     DOCKER_HOST: tcp://docker:2375
    -     DOCKER_TLS_CERTDIR: ""
    -   script:
    -     - apk add --no-cache curl bash
    -     - curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
    -     - curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
    -     - chmod +x kubectl && mv kubectl /usr/local/bin/
    -     - curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
    -     - k3d cluster create ci --servers 1 --agents 1
    -     - helm create webapp && helm install webapp ./webapp
    -     - kubectl get pods -A
    -     - k3d cluster delete ci
    - YAML
  - Acceptance: Pipeline runs in GitLab and completes.
  - Evidence: Pipeline green
  - Est. Time: 20 min
  - Tags: gitlab-ci


## 4. Dev Debugging & Middleware

- [ ] **P4-01** — Create ConfigMap & mount into pod

  - Commands/Hints:
    - kubectl create configmap appconf --from-literal GREETING='Hello Felix' -n demo
    - # Patch Deployment to mount as env var or volume; confirm in pod.
  - Acceptance: App reads GREETING from ConfigMap.
  - Evidence: Pod env/served content shows value
  - Est. Time: 10 min
  - Tags: configmap

- [ ] **P4-02** — Create Secret for sensitive config

  - Commands/Hints:
    - kubectl create secret generic appsecret --from-literal PASSWORD='P@ssw0rd!' -n demo
    - # Mount as env var; ensure not printed in logs.
  - Acceptance: Secret value available to pod securely.
  - Evidence: Pod env shows from secret (no logs leak)
  - Est. Time: 8 min
  - Tags: secret

- [ ] **P4-03** — PersistentVolumeClaim for app data

  - Commands/Hints:
    - cat > pvc.yaml <<'YAML'
    - apiVersion: v1
    - kind: PersistentVolumeClaim
    - metadata: {name: data}
    - spec:
    -   accessModes: ["ReadWriteOnce"]
    -   resources: { requests: { storage: 1Gi } }
    - YAML
    - kubectl apply -f pvc.yaml
    - # Mount in Deployment at /data
  - Acceptance: PVC Bound; data persists across pod restarts.
  - Evidence: Create file in /data then restart pod
  - Est. Time: 12 min
  - Tags: storage,pvc

- [ ] **P4-04** — Ingress TLS with self-signed cert

  - Commands/Hints:
    - openssl req -x509 -nodes -days 365 -newkey rsa:2048           -keyout tls.key -out tls.crt -subj "/CN=web.local"
    - kubectl create secret tls web-tls --cert=tls.crt --key=tls.key -n demo
    - # Update Ingress: add tls: hosts [web.local], secretName: web-tls
    - curl -k -H "Host: web.local" https://127.0.0.1/
  - Acceptance: HTTPS works via Ingress with -k.
  - Evidence: curl output over https
  - Est. Time: 12 min
  - Tags: ingress,tls

- [ ] **P4-05** — Use stern to tail logs across pods

  - Commands/Hints:
    - # Install stern (or use kubectl -n demo logs -l app=web -f)
    - stern -n demo web || kubectl logs -l app=web -n demo -f
  - Acceptance: Streaming logs from all replicas.
  - Evidence: Terminal log stream
  - Est. Time: 4 min
  - Tags: logs,stern

- [ ] **P4-06** — Diagnose CrashLoopBackOff (intentional)

  - Commands/Hints:
    - # Set bad image tag, observe CrashLoopBackOff, then fix.
    - kubectl set image deploy/web nginx=nginx:doesnotexist
    - kubectl describe po | grep -A3 'Last State'
    - # Revert to good image.
    - kubectl set image deploy/web nginx=nginx:1.25
  - Acceptance: You can identify cause, then recover.
  - Evidence: Before/after describe outputs
  - Est. Time: 10 min
  - Tags: debug,rollout

- [ ] **P4-07** — NetworkPolicy to restrict traffic (optional)

  - Commands/Hints:
    - cat > deny-all.yaml <<'YAML'
    - apiVersion: networking.k8s.io/v1
    - kind: NetworkPolicy
    - metadata: { name: deny-all, namespace: demo }
    - spec:
    -   podSelector: {}
    -   policyTypes: ["Ingress"]
    - YAML
    - kubectl apply -f deny-all.yaml
    - # Observe blocked traffic, then delete the policy.
  - Acceptance: Traffic blocked until policy removed or allowed.
  - Evidence: Curl timeouts then success after revert
  - Est. Time: 12 min
  - Tags: networkpolicy,security

- [ ] **P4-08** — Port-forward to debug locally

  - Commands/Hints:
    - kubectl port-forward deploy/web 8080:80
    - curl http://127.0.0.1:8080/
  - Acceptance: Local port 8080 proxies to pod.
  - Evidence: curl success
  - Est. Time: 4 min
  - Tags: port-forward

- [ ] **P4-09** — Compare Docker Compose vs Kubernetes

  - Commands/Hints:
    - # Take a small Compose file and convert with Kompose (optional).
    - # kompose convert -f docker-compose.yaml
    - # Discuss differences: services vs deployments, env/volumes, networking.
  - Acceptance: You can explain mapping between Compose and K8s.
  - Evidence: Short written summary (bullet points)
  - Est. Time: 15 min
  - Tags: compose,explanation

- [ ] **P4-10** — Client explanation rehearsal (Ingress/Helm)

  - Commands/Hints:
    - # Record a 2–3 minute explanation:
    - # - Why Ingress vs. NodePort
    - # - How Helm standardizes deployments & rollback
    - # - How CI uses ephemeral clusters for safety
  - Acceptance: Clear 2–3 min talk track without jargon.
  - Evidence: Audio notes / bullet summary
  - Est. Time: 10 min
  - Tags: communication,client
