Bro, let's set up a complete **Istio Service Mesh lab on your MacBook using a local Kubernetes cluster**.

We'll do this practically, not just install Istio. By the end, you'll be able to deploy microservices, inject Envoy sidecars, configure traffic routing, enable mTLS, monitor traffic, and access Kiali.

## **1. What we are going to build**

[⎈ Getting Started with Istio: A Hands-On Guide for Beginners ⎈ | by Anvesh Muppeda | Medium](https://images.openai.com/static-rsc-4/_q5l0ntNTIlzmB-vHQStbU0s6DXpYRs8LjcVIjuxTfXIq72HFYX7sXFx99qYcsA5ofSQZVaTRW0jqHruhet3P9bgfIU1oqiS7sMF2IlCRg1NafN_TWveejpi63ORLJ2pPNDtuJSTri6vAPUos3xpgwrp0Vkxb0M9uIe7sbuCsAo?purpose=inline)

[medium.com](https://medium.com/%40muppedaanvesh/getting-started-with-istio-a-hands-on-guide-for-beginners-0f73939e153a?utm_source=chatgpt.com)

Our lab architecture:

**MacBook – Apple Silicon**

Docker Desktop

**Local Kubernetes Cluster**

**Node 1**

Control plane

**Node 2**

Worker

**Node 3**

Worker

**Istio Control Plane – istiod**

Configuration, certificates, service discovery

**Application A**

App + Envoy

**Application B**

App + Envoy

**Istio Ingress Gateway**

External traffic enters the mesh

We'll use **Istio's sidecar mode** first. It's an excellent way to understand the Envoy proxy architecture and traffic interception.

## **2. Prerequisites**

We'll use your Apple Silicon MacBook and Docker Desktop.

Install or verify these tools:

- Docker Desktop
- kubectl
- Helm
- kind (optional, if you choose a separate kind cluster)
- istioctl (we'll install this in the next step)

Open your Mac terminal.

**Step 1 – Check Docker**

```
docker version
docker info
```

**Step 2 – Check kubectl**

```
kubectl version --client
```

**Step 3 – Check Helm**

```
helm version
```

**Step 4 – Check your current Kubernetes context**

```
kubectl config current-context
kubectl get nodes -o wide
```

You previously used Docker Desktop Kubernetes with three ARM64 nodes. We can reuse that cluster if it is still available.

Don't create another cluster unnecessarily.

## **3. Download and install Istio CLI**

Istio provides a CLI called `istioctl`.

It is similar to:

- `kubectl` – manages Kubernetes resources.
- `helm` – manages Kubernetes packages.
- `istioctl` – installs, configures, validates and troubleshoots Istio.

**Step 1 – Download Istio**

```
cd ~/Downloads

curl -L https://istio.io/downloadIstio | sh -
```

This downloads the latest stable release and extracts it.

The current documentation identifies Istio 1.32.1 as the release. The download script selects the appropriate macOS architecture.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://istio.io\&sz=32)

Istio+1



**Step 2 – Move into the extracted directory**

```
cd istio-1.32.1
```

If the downloaded version differs, use the actual extracted directory name.

**Step 3 – Add istioctl to PATH**

```
export PATH=$PWD/bin:$PATH
```

Make it permanent in your ZSH configuration:

```
echo 'export PATH=$HOME/Downloads/istio-1.32.1/bin:$PATH' >> ~/.zshrc

source ~/.zshrc
```

**Step 4 – Verify installation**

```
istioctl version
```

Also verify architecture:

```
file "$(which istioctl)"
```

You should see an ARM64-compatible executable (`arm64`).

## **4. Install Istio on your Kubernetes cluster**

First, make sure you're targeting the correct cluster.

```
kubectl config current-context

kubectl get nodes -o wide
```

If you're using Docker Desktop Kubernetes, your context will normally be:

```
docker-desktop
```

Check the cluster health:

```
kubectl get nodes

kubectl get pods -A
```

Now install Istio.

**Step 1 – Create the Istio system namespace**

The installer can create this namespace automatically, so this step is optional.

```
kubectl create namespace istio-system
```

**Step 2 – Install the demo profile**

```
istioctl install --set profile=demo -y
```

Why `demo`?

Istio has different installation profiles:

| Profile | Purpose                      |
| ------- | ---------------------------- |
| default | General-purpose installation |
| demo    | Learning and testing         |
| minimal | Control plane only           |
| ambient | Ambient mesh architecture    |
| empty   | Custom installation          |

For this lab, `demo` is suitable because it includes the control plane and ingress/egress gateways.

The demo profile is intended for evaluation, not production.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://istio.io\&sz=32)

Istio+1



**Step 3 – Verify Istio installation**

```
kubectl get pods -n istio-system
```

Expected components include:

```
istiod
istio-ingressgateway
istio-egressgateway
```

Check services:

```
kubectl get svc -n istio-system
```

Check Istio health:

```
istioctl verify-install
```

Check the installation configuration:

```
istioctl profile list
```

## **5. Understand Istio sidecar injection**

This is one of the most important steps.

Normally, when you deploy an application in Kubernetes, you get:

**Without Istio**

Application Container

One application container in the Pod

With Istio sidecar injection:

**With Istio**

**Application Container**

**Envoy Sidecar Proxy**

Traffic interception, mTLS, routing and telemetry

Two containers inside the same Pod

Istio automatically injects Envoy when a new Pod is created in a namespace where injection is enabled.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://istio.io\&sz=32)

Istio



**Step 1 – Create a dedicated namespace**

Let's create a namespace for our lab rather than using `default`.

```
kubectl create namespace istio-lab
```

**Step 2 – Enable automatic injection**

```
kubectl label namespace istio-lab istio-injection=enabled
```

Verify:

```
kubectl get namespace istio-lab --show-labels
```

Expected:

```
NAME        STATUS   AGE   LABELS
istio-lab   Active   ...   istio-injection=enabled
```

Important: Injection happens when Pods are created. If you enable injection after deploying an application, restart its Pods.

## **6. Deploy your first Istio application – Bookinfo**

Istio provides a sample microservices application called Bookinfo.

This is a great way to understand service-to-service communication.

[Deploy a sample application](https://images.openai.com/static-rsc-4/TcgWt5A45V5xFbYXPqRNAOfSYsRPy4ZHmZBhCkUTtdDrYpneDexNujCuxSy86AFJQQAAazGsbGTxOSNfhEkzJwpDHCSowRK-pQljUZFHGp-816RhicqrRGTcwRpEhSHCoSdtyYNy_ocd_T5ubHpiPGKUuBYLGCx8SWlX20BpTNc?purpose=inline)

[layer5.io](https://layer5.io/learn/learning-paths/mastering-service-meshes-for-developers/introduction-to-service-meshes/istio/deploy-an-application?utm_source=chatgpt.com)

Bookinfo contains four microservices:

| Service     | Responsibility            |
| ----------- | ------------------------- |
| Productpage | Displays the product page |
| Details     | Provides book information |
| Reviews     | Provides reviews          |
| Ratings     | Provides ratings          |

The Reviews service has three versions:

- reviews-v1
- reviews-v2
- reviews-v3

This will help us later demonstrate traffic splitting and canary deployments.

**Step 1 – Deploy Bookinfo**

Make sure you're in the extracted Istio directory.

```
cd ~/Downloads/istio-1.32.1
```

Deploy:

```
kubectl apply \
  -n istio-lab \
  -f samples/bookinfo/platform/kube/bookinfo.yaml
```

**Step 2 – Check deployments**

```
kubectl get deployments -n istio-lab
```

**Step 3 – Check Pods**

```
kubectl get pods -n istio-lab
```

Expected result

Each application Pod should eventually show:

```
READY   STATUS
2/2     Running
```

Why 2/2?

1. First container: Your application.
2. Second container: Istio Envoy sidecar.

If you see `1/1`, injection probably did not happen.

**Step 4 – Verify the Envoy proxy**

```
kubectl get pods -n istio-lab
```

Get a Pod name:

```
POD=$(kubectl get pod \
  -n istio-lab \
  -l app=productpage \
  -o jsonpath='{.items[0].metadata.name}')
```

Check its containers:

```
kubectl get pod "$POD" \
  -n istio-lab \
  -o jsonpath='{.spec.containers[*].name}'

echo
```

Expected:

```
productpage istio-proxy
```

**Step 5 – Check Envoy configuration**

```
istioctl proxy-status
```

This command shows the connection and synchronization status of Envoy proxies with Istio's control plane.

You can also inspect a proxy:

```
istioctl proxy-config all "$POD" -n istio-lab
```

## **7. Configure Istio Ingress Gateway**

Now we want to access Bookinfo from our Mac browser.

The traffic flow will look like this:

**Mac Browser**

localhost:8080

**Istio Ingress Gateway**

Envoy Proxy

**Productpage Service**

**Reviews / Details / Ratings**

We'll use the modern Kubernetes Gateway API instead of the older Istio Gateway and VirtualService configuration for this first example.

**Step 1 – Install Gateway API CRDs**

```
kubectl get crd gateways.gateway.networking.k8s.io
```

If the CRD does not exist:

```
kubectl kustomize \
  "github.com/kubernetes-sigs/gateway-api/config/crd?ref=v1.7.0" \
  | kubectl apply -f -
```

**Step 2 – Deploy the Bookinfo Gateway**

```
kubectl apply \
  -n istio-lab \
  -f samples/bookinfo/gateway-api/bookinfo-gateway.yaml
```

**Step 3 – Change gateway service to ClusterIP**

```
kubectl annotate gateway bookinfo-gateway \
  networking.istio.io/service-type=ClusterIP \
  -n istio-lab
```

**Step 4 – Check Gateway**

```
kubectl get gateway -n istio-lab

kubectl get httproute -n istio-lab

kubectl get svc -n istio-lab
```

Wait until the Gateway's `PROGRAMMED` condition becomes `True`.

**Step 5 – Port-forward the Gateway**

```
kubectl port-forward \
  -n istio-lab \
  svc/bookinfo-gateway-istio \
  8080:80
```

Keep this terminal open.

Open another terminal and execute:

```
curl http://localhost:8080/productpage
```

Now open your browser:

[Open Bookinfo application](http://localhost:8080/productpage?utm_source=chatgpt.com)

You should see the Bookinfo application.

The above Gateway API workflow follows the current Istio getting-started guide, adapted to our dedicated namespace.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://istio.io\&sz=32)

Istio



## **8. Install Kiali dashboard**

Now let's install Kiali.

Kiali is the dashboard used to visualize your service mesh.

It helps you understand:

- Which services communicate with each other.
- How traffic flows between microservices.
- Which Envoy proxies are healthy.
- HTTP request rates and response codes.
- Service mesh topology.
- mTLS status and configuration.

[Istio / Getting Started without the Gateway API](https://images.openai.com/static-rsc-4/Fii4WkUpX3u9nekW8OS2lWGVx8MG7eksXJbL1mrc3xcxvshfiOY9wdTEhd7FrEzA5YrPCLVM_6fRZcfX8-n1p0fvqVZzhWJsDHLPUkjoxEoGB3k4CpijD09vsj8xEsKL2xYuGPiTefZpcNd4o02QqAUXK51URlNIlkD3vM9pq6M?purpose=inline)

[istio.io](https://istio.io/latest/docs/setup/additional-setup/getting-started-istio-apis/?utm_source=chatgpt.com)

**Step 1 – Install monitoring addons**

From your Istio installation directory:

```
kubectl apply -f samples/addons
```

This installs available sample addons, including Kiali, Prometheus, Grafana and Jaeger.

**Step 2 – Wait for deployments**

```
kubectl get pods -n istio-system -w
```

Wait until the relevant Pods become ready.

You can also check:

```
kubectl rollout status deployment/kiali -n istio-system
```

**Step 3 – Open Kiali**

```
istioctl dashboard kiali
```

This opens the Kiali dashboard in your browser.

Navigate to:

1. Graph
2. Select namespace `istio-lab`
3. Generate some traffic to Bookinfo.
4. Observe service-to-service communication.

Generate traffic:

```
for i in {1..100}; do
  curl -s -o /dev/null \
    http://localhost:8080/productpage
done
```

Keep the port-forward terminal running while generating traffic.

## **9. Enable mutual TLS (mTLS)**

This is an important Istio security feature.

Normally, services can communicate over unencrypted HTTP inside a Kubernetes cluster.

Istio can encrypt service-to-service communication using mutual TLS.

[How Istio's mTLS Traffic Encryption Works as Part of a Zero …](https://images.openai.com/static-rsc-4/Ru_LfEa4yzVqVzJdbu13dUDqXJ71A4wU5x8VPqM9H6skVio3OBMrgJv1tX-mt6Ixi3jtl3ki3gK3DLTvWv4okHQ3q33nMklQxRsJK2R84gkETr7lBdFOugOLhpSB8DEAA-Fhr0pXwHswdqF_A6IV-OYb5K6aqDWQrtRM_tecy2o?purpose=inline)

[jimmysong.io](https://jimmysong.io/blog/understanding-the-tls-encryption-in-istio/?utm_source=chatgpt.com)

With mTLS:

1. Service A's Envoy proxy identifies itself.
2. Service B's Envoy proxy identifies itself.
3. Both proxies authenticate their identities using certificates.
4. Communication is encrypted.

**Step 1 – Create PeerAuthentication**

Create a file:

```
mkdir -p ~/istio-lab/security
cd ~/istio-lab/security

vi peer-authentication.yaml
```

Add:

```
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-lab
spec:
  mtls:
    mode: STRICT
```

**Step 2 – Apply the configuration**

```
kubectl apply -f peer-authentication.yaml
```

**Step 3 – Verify**

```
kubectl get peerauthentication -n istio-lab
```

Expected:

```
NAME      MODE     AGE
default   STRICT   ...
```

What does STRICT mean?

- Only authenticated mTLS connections are accepted by the protected workloads.
- Plaintext connections from non-mesh clients to those workloads are rejected.
- Sidecar-to-sidecar communication uses mutual TLS.

Important: Apply STRICT after your workloads have successfully received their Envoy sidecars.

## **10. Configure traffic routing**

Now let's do something interesting.

Suppose your application has three versions:

```
reviews-v1
reviews-v2
reviews-v3
```

You want all traffic to go to version 1.

Then later, you want:

- 80% traffic to v1
- 20% traffic to v2

This is called traffic splitting.

We'll use Istio's `DestinationRule` and `VirtualService` APIs.

**Step 1 – Create DestinationRule**

Create:

```
vi reviews-destination-rule.yaml
```

Configuration:

```
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
  namespace: istio-lab
spec:
  host: reviews
  subsets:
    - name: v1
      labels:
        version: v1

    - name: v2
      labels:
        version: v2

    - name: v3
      labels:
        version: v3
```

This defines three subsets of the Reviews service.

**Step 2 – Create VirtualService**

Create:

```
vi reviews-virtual-service.yaml
```

Configuration:

```
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
  namespace: istio-lab
spec:
  hosts:
    - reviews

  http:
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 80

        - destination:
            host: reviews
            subset: v2
          weight: 20
```

**Step 3 – Apply both configurations**

```
kubectl apply -f reviews-destination-rule.yaml

kubectl apply -f reviews-virtual-service.yaml
```

**Step 4 – Verify**

```
kubectl get destinationrule -n istio-lab

kubectl get virtualservice -n istio-lab
```

**Traffic distribution**

**reviews-v1**

# **80%**

**reviews-v2**

# **20%**

Configured traffic weights, not guaranteed exact request counts over a small sample.

This is the foundation of a canary deployment strategy.

## **11. Important Istio commands**

Keep these commands in your technical notes.

| Command                               | Purpose                               |
| ------------------------------------- | ------------------------------------- |
| `istioctl version`                    | Check Istio version                   |
| `istioctl install`                    | Install Istio                         |
| `istioctl verify-install`             | Verify installation                   |
| `istioctl proxy-status`               | Check Envoy synchronization           |
| `istioctl proxy-config all POD -n NS` | Inspect Envoy configuration           |
| `istioctl analyze -n istio-lab`       | Analyze configuration                 |
| `istioctl describe pod POD -n NS`     | Inspect Istio configuration for a Pod |
| `kubectl get peerauthentication -A`   | Check mTLS policies                   |
| `kubectl get virtualservice -A`       | List routing policies                 |
| `kubectl get destinationrule -A`      | List destination policies             |
| `kubectl get gateway -A`              | List gateways                         |

## **12. Troubleshooting common problems**

These are the problems you should know how to diagnose.

| Problem                 | What to check                                |
| ----------------------- | -------------------------------------------- |
| Pod showing 1/1         | Sidecar injection label                      |
| Pod showing 0/2         | Application or Envoy container logs          |
| Istiod not running      | Control plane logs and resources             |
| Envoy not connected     | `istioctl proxy-status`                      |
| Gateway not working     | Gateway and HTTPRoute status                 |
| mTLS connection failure | PeerAuthentication and proxy configuration   |
| Kiali graph empty       | Generate traffic and check Prometheus        |
| ImagePullBackOff        | Image availability and registry connectivity |

**Useful troubleshooting commands**

Check all Istio components:

```
kubectl get pods -n istio-system -o wide
```

Check application Pods:

```
kubectl get pods -n istio-lab -o wide
```

Check application logs:

```
kubectl logs -n istio-lab \
  deployment/productpage-v1 \
  -c productpage
```

Check Envoy logs:

```
kubectl logs -n istio-lab \
  deployment/productpage-v1 \
  -c istio-proxy
```

Check Istiod logs:

```
kubectl logs -n istio-system \
  deployment/istiod
```

Analyze configuration:

```
istioctl analyze -n istio-lab
```

Check sidecar injection:

```
istioctl experimental check-inject \
  -n istio-lab \
  -l app=productpage
```

If injection is missing, verify the namespace label and recreate the Pods:

```
kubectl rollout restart deployment -n istio-lab
```

## **13. Complete lab architecture**

After completing these steps, your lab should look like this:

[ISTIO Observability Demonstration (Part-II) | by Manojit Das | Medium](https://images.openai.com/static-rsc-4/nV5ZVFWCUZZTuLXSHGrw06YfVvdDkoVKv9VOe4JdJZUZSU6NbNsFzP96i-34RoIuozoMMCaBTpJRFeMif5AS2Wdl0tXEqNTwm18KtURQuAjAuCdFaIDD1JM_iu8QXLca6BNkyAl4T3u_d-YjT9u8i-idepvc2lUNlkg4OYAVDEk?purpose=inline)

[medium.com](https://medium.com/%40manojit123/istio-observability-demonstration-part-ii-e9213059daab?utm_source=chatgpt.com)

| Component           | What you learn             |
| ------------------- | -------------------------- |
| istiod              | Control plane              |
| Envoy               | Data plane                 |
| Ingress Gateway     | External traffic           |
| Gateway API         | Gateway configuration      |
| VirtualService      | Traffic routing            |
| DestinationRule     | Subsets and load balancing |
| PeerAuthentication  | mTLS                       |
| AuthorizationPolicy | Access control             |
| Kiali               | Service mesh visualization |
| Prometheus          | Metrics                    |
| Grafana             | Monitoring dashboards      |
| Jaeger              | Distributed tracing        |

## **14. Cleanup – Remove Istio from your cluster**

When you finish experimenting:

**Remove Bookinfo:**

```
kubectl delete -f samples/bookinfo/platform/kube/bookinfo.yaml \
  -n istio-lab

kubectl delete -f samples/bookinfo/gateway-api/bookinfo-gateway.yaml \
  -n istio-lab
```

**Remove monitoring addons:**

```
kubectl delete -f samples/addons
```

**Remove Istio:**

```
istioctl uninstall --purge -y
```

**Remove namespace:**

```
kubectl delete namespace istio-system

kubectl delete namespace istio-lab
```

If you installed Gateway API CRDs solely for this lab and have no other workloads using them, you can remove them too.

```
kubectl kustomize \
  "github.com/kubernetes-sigs/gateway-api/config/crd?ref=v1.7.0" \
  | kubectl delete -f -
```

Do not delete shared CRDs if another application or cluster component depends on them.

## **15. Your Istio learning roadmap**

Once installation is successful, I recommend learning in this order:

**Learning checklist**

0/11 completed

**1. Istio architecture and components**

istiod, Envoy, control plane and data plane

**2. Sidecar injection**

Automatic and manual injection

**3. Istio Gateway and Gateway API**

Ingress traffic and external access

**4. VirtualService**

Host-based and path-based routing

**5. DestinationRule**

Subsets, load balancing and connection pools

**6. Traffic shifting**

Canary deployments and weighted routing

**7. Fault injection**

Timeouts, delays and failures

**8. mTLS**

PeerAuthentication and certificate management

**9. AuthorizationPolicy**

Service-to-service access control

**10. Kiali and observability**

Metrics, tracing and service topology

**11. Istio with Helm and ArgoCD**

GitOps-based service mesh deployment

## **16. Official documentation**

Use these as your reference:

- [Istio Getting Started](https://istio.io/latest/docs/setup/getting-started/?utm_source=chatgpt.com)
- [Istio Installation with istioctl](https://istio.io/latest/docs/setup/install/istioctl/?utm_source=chatgpt.com)
- [Istio Traffic Management](https://istio.io/latest/docs/concepts/traffic-management/?utm_source=chatgpt.com)
- [Istio Security](https://istio.io/latest/docs/concepts/security/?utm_source=chatgpt.com)
- [Istio Diagnostic Tools](https://istio.io/latest/docs/ops/diagnostic-tools/?utm_source=chatgpt.com)

## **My recommendation: Start with installation, then integrate your Axion application**

Your existing Axion microservices architecture is a useful next practical exercise.

We can eventually integrate:

- axion-ui
- axion-telemetry
- axion-simulator
- axion-ingestion
- PostgreSQL

Then configure Istio to manage communication between those services.

**One important distinction:** Istio does not replace Kubernetes Services. Kubernetes Services continue providing service discovery and stable networking; Istio adds traffic management, security and observability.

And you don't need a separate NGINX Ingress Controller if you use the Istio Ingress Gateway for external application traffic.

Recommended first milestone

Get Bookinfo running with `2/2 Running` Pods, open it through the Istio Gateway, and see its traffic graph in Kiali.

After that, we can migrate your Axion microservices into the mesh.&#x20;