# Blue/Green CI/CD: end-to-end setup

Ya guide madhye GitHub, Jenkins, Amazon ECR, Amazon EKS, Argo CD, Argo Rollouts ani Gateway API yanchya madhun ya project cha build/deploy flow dila aahe.

## Ya project cha flow

```text
green/ madhil code push
  -> GitHub webhook
  -> Jenkins Docker image build karto
  -> ECR madhye build-number tag push karto
  -> Jenkins deployment/rollout.yaml madhil image tag update karun GitHub la push karto
  -> Argo CD Git madhun manifests sync karto
  -> Argo Rollouts active/preview services update karto
  -> Envoy Gateway HTTPRoute active la 25%, preview la 75% traffic pathavto
```

Jenkins Kubernetes madhye deploy karat nahi; tyala EKS admin access denyachi garaj nahi. Jenkins image ECR madhye push karto ani GitOps manifest update karto. Cluster madhil Argo CD Git madhun to badal deploy karto.

## Project madhil mahattvache settings

| Setting | Value |
|---|---|
| AWS region | `us-east-1` |
| AWS account | `288839812643` |
| ECR repository | `bluegreen` |
| Jenkins image build context | `./green` |
| Kubernetes namespace | `demo` |
| Argo CD application | `bluegreen-app` |
| Current EKS cluster | `heritage-cluster` |

`cluster.yaml` madhye `bluegreen-eks` ha sample cluster name aahe. To current `heritage-cluster` peksha vegla aahe. `eksctl create cluster -f cluster.yaml` chalavlyas vegla billable cluster tayar hou shakto. Existing cluster vaprat asal tar cluster-create step skip karun `aws eks update-kubeconfig` vapra.

## 1. Prerequisites ani AWS access

Mac var AWS CLI, `eksctl`, `kubectl` ani Helm install naslyas:

```bash
brew install awscli eksctl kubectl helm
```

AWS access sathi AWS SSO/profile vapra; AWS access keys GitHub, Jenkinsfile kiwa documentation madhye commit karu naka.

```bash
aws sts get-caller-identity
```

Output madhil account `288839812643` asava. Vegla account dislyas ECR/EKS commands chalavnyapurvi yogya AWS profile select kara.

### Existing EKS cluster la connect kara

```bash
aws eks update-kubeconfig --region us-east-1 --name heritage-cluster
kubectl config current-context
kubectl get nodes
```

### Navin EKS cluster tayar karaycha asel

Fakt navin cluster kharach pahije asel tarch ha step kara. EKS control plane ani EC2 nodes che charges lagu hotat.

1. `cluster.yaml` madhil `metadata.name` la tumhala hava aslela **navin, unique** cluster name dya.
2. Node group cha instance type ani node count tumchya workload/budget pramane badla.
3. Mag:

```bash
eksctl create cluster -f cluster.yaml
aws eks update-kubeconfig --region us-east-1 --name <tumcha-cluster-name>
kubectl get nodes
```

`<tumcha-cluster-name>` tumhi `cluster.yaml` madhye dilelya navane badla. Existing `heritage-cluster` punha create karu naka.

## 2. ECR repository ani IAM permissions

ECR repository ekdach tayar kara. Repository already asel tar `create-repository` step skip kara.

```bash
aws ecr describe-repositories \
  --repository-names bluegreen \
  --region us-east-1
```

Repository nasel tar:

```bash
aws ecr create-repository \
  --repository-name bluegreen \
  --region us-east-1 \
  --image-scanning-configuration scanOnPush=true
```

### Jenkins EC2 IAM role

Jenkins EC2 la instance role/profile attach kara. Role la fakt `bluegreen` ECR repository madhye image push permissions dya. Custom policy cha udaharan:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:CompleteLayerUpload",
        "ecr:InitiateLayerUpload",
        "ecr:PutImage",
        "ecr:UploadLayerPart"
      ],
      "Resource": "arn:aws:ecr:us-east-1:288839812643:repository/bluegreen"
    }
  ]
}
```

Jenkins job chya build node var verify kara:

```bash
aws sts get-caller-identity
aws ecr describe-repositories --repository-names bluegreen --region us-east-1
```

### EKS node IAM role

EKS worker-node role la ECR madhun image pull karnyachi permission havi. `AmazonEC2ContainerRegistryReadOnly` managed policy vapru shakta, kiwa fakt repository sathi `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` allow karanari custom policy dya.

Jenkins role ani EKS node role vegle theva. Same AWS account madhye ECR vaparlyas cross-account ECR repository policy lagat nahi.

## 3. Amazon Linux 2023 var Jenkins install kara

Ha section Jenkins EC2 var **Amazon Linux 2023** sathi aahe.

```bash
sudo dnf update -y
sudo dnf install -y fontconfig java-21-amazon-corretto git docker awscli-2

sudo wget -O /etc/yum.repos.d/jenkins.repo \
  https://pkg.jenkins.io/rpm-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2023.key
sudo dnf install -y jenkins

sudo usermod -aG docker jenkins
sudo systemctl enable --now docker
sudo systemctl enable --now jenkins
sudo systemctl restart jenkins
```

Service check:

```bash
sudo systemctl --no-pager status jenkins
sudo -u jenkins aws sts get-caller-identity
sudo -u jenkins docker info
```

Initial setup madhye Jenkins ne dakhavleli password file madhun vacha:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Browser madhye Jenkins ughda, password taka, **Install suggested plugins** kara ani admin user tayar kara.

### Jenkins suraksha

- Jenkins port `8080` internet-sathi `0.0.0.0/0` la open thevu naka.
- Production sathi HTTPS reverse proxy/domain vapra. Security Group madhye `8080` fakt proxy/load balancer varun allow kara; SSH `22` tumchya admin IP purta theva.
- PAT kiwa AWS access keys Jenkinsfile madhye thevu naka.

## 4. Jenkins plugins, GitHub credential ani job

### Plugins

Jenkins madhye **Manage Jenkins → Plugins** madhun he install/verify kara:

- Pipeline
- Git
- GitHub
- Credentials Binding

Ha Jenkinsfile shell madhun `docker` vaparto; mhanun Docker Pipeline plugin mandatory nahi.

### GitHub PAT credential

GitHub madhye fine-grained PAT tayar kara:

- Repository access: fakt `bluegreen-argocd`
- Repository permission: **Contents: Read and write**
- Token expire/rotate zalyas Jenkins credential update kara.

Jenkins madhye **Manage Jenkins → Credentials → System → Global credentials → Add Credentials**:

- Kind: **Username with password**
- Username: `ingleprayagraj7713-gif`
- Password: GitHub PAT
- ID: `git_hub`

Token console output madhye print/share karu naka.

### Pipeline job

**New Item → Pipeline** madhye `bluegreen-cicd` job tayar kara:

1. **Definition:** `Pipeline script from SCM`
2. **SCM:** Git
3. **Repository URL:** `https://github.com/ingleprayagraj7713-gif/bluegreen-argocd.git`
4. **Branch Specifier:** `*/main`
5. **Script Path:** `Jenkinsfile`
6. **Build Triggers:** `GitHub hook trigger for GITScm polling`

Job cha build agent var Docker, AWS CLI ani IAM instance role available pahije.

### GitHub webhook

GitHub repo madhye **Settings → Webhooks → Add webhook**:

- Payload URL: `https://<tumcha-jenkins-domain>/github-webhook/`
- Content type: `application/json`
- Events: **Just the push event**
- Secret: Jenkins madhye tyachi verification configure keli nasel tar rikama theva.
- Active: checked

GitHub webhook la Jenkins internet varun HTTPS ne reachable pahije. **Recent Deliveries** madhye response `200` yeto ka check kara.

## 5. EKS madhye Argo CD ani Argo Rollouts

He commands EKS context set aslelya Mac terminal madhun chalva.

```bash
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl create namespace argo-rollouts --dry-run=client -o yaml | kubectl apply -f -
kubectl apply --server-side -n argo-rollouts \
  -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
```

Rollouts install sathi `--server-side` vapra; mota CRDs var client-side `kubectl apply` annotation-size error deu shakto.

Ready status:

```bash
kubectl get pods -n argocd
kubectl get pods -n argo-rollouts
kubectl get crd rollouts.argoproj.io
```

## 6. Gateway API ani Envoy Gateway install kara

Project sadhya Envoy Gateway `v1.10.1` vaparto. Helm install Gateway API CRDs ani Envoy Gateway controller install karto:

```bash
helm upgrade --install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.10.1 \
  --namespace envoy-gateway-system \
  --create-namespace

kubectl wait --timeout=5m \
  -n envoy-gateway-system \
  deployment/envoy-gateway \
  --for=condition=Available

kubectl get crd gateways.gateway.networking.k8s.io \
  httproutes.gateway.networking.k8s.io
```

Gateway/HTTPRoute controller ready honyapurvi `deployment/argocd-app.yaml` sync karu naka. Ya project madhil `deployment/gateway.yaml` Envoy service `ClusterIP` thevto, mhanun app traffic sathi public LoadBalancer tayar hot nahi. LoadBalancer type badalnyapurvi AWS cost ani public/internal exposure tharva.

## 7. Argo CD madhye project application register kara

Repo public aahe. EKS context barobar aslyachi khatri karun:

```bash
kubectl apply -f deployment/argocd-app.yaml
kubectl get applications.argoproj.io bluegreen-app -n argocd
```

Application madhye automated sync, prune ani self-heal enabled aahet. Application `deployment/` madhil namespace, services, rollout, GatewayClass, Gateway ani HTTPRoute sync karto.

Argo Rollouts Blue/Green preview var pause aslyas Argo CD health `Suspended` dakhavu shakto. `autoPromotionEnabled: false` asताना ha expected state aahe; `kubectl get rollout` ani pod readiness suddha tapaasa.

Argo CD UI local madhun pahanyasathi (optional):

```bash
kubectl port-forward -n argocd svc/argocd-server 8081:443
```

Browser madhye `https://localhost:8081` ughda. Initial admin password:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath='{.data.password}' | base64 --decode; echo
```

## 8. CI/CD release flow

Pratyek normal `main` push var Jenkins:

1. Repo checkout karto.
2. `./green` madhun Docker image build karto.
3. Image tag mhanun Jenkins `BUILD_NUMBER` vaprun account `288839812643` chya ECR madhye push karto.
4. `deployment/rollout.yaml` madhil image tag update karto.
5. `[skip ci]` message aslela manifest commit `main` var push karto; tyamule toch commit parat image build karat nahi.
6. Argo CD navin manifest sync karto; Argo Rollouts green preview pods tayar karto.

Image tag `latest` peksha build number vapra; pratyek release la vegla tag milto. Build status Jenkins madhye **Console Output** ani **Stage View** madhun check kara. GitHub push nantar Jenkins build trigger na zalyas webhook delivery, job trigger setting ani GitHub plugin verify kara.

> Jenkinsfile sadhya `[skip ci]` naslelya `main` commits var image build karto—documentation/config-only commit suddha build trigger karel. Release karaycha nasel tar commit message madhye `[skip ci]` vaparla jau shakto.

Jenkins manifest commit mule local branch mage padlyas:

```bash
git pull --rebase --autostash origin main
```

`git push --force` karu naka.

## 9. 25% blue / 75% green traffic ani local testing

`deployment/http-route.yaml` weights:

- `bluegreen-active`: 25
- `bluegreen-preview`: 75

Blue/Green rollout madhye `active` stable blue version ani `preview` navin green version aahet. `autoPromotionEnabled: false` aslyamule preview pause var rahu shakto; Gateway route tari active la 25%, preview la 75% pathavto.

Gateway ani route verify kara:

```bash
kubectl get gatewayclass bluegreen-envoy
kubectl get gateway bluegreen-gateway -n demo
kubectl get httproute bluegreen-route -n demo -o yaml
kubectl get pods,svc -n demo
```

Expected: Gateway `Programmed=True`; HTTPRoute conditions `Accepted=True` ani `ResolvedRefs=True`; route backend weights 25/75.

Local browser madhun traffic paha. Pratham proxy service name shodha, mag port-forward kara:

```bash
ENVOY_SERVICE=$(kubectl get svc -n envoy-gateway-system \
  -l gateway.envoyproxy.io/owning-gateway-name=bluegreen-gateway,gateway.envoyproxy.io/owning-gateway-namespace=demo \
  -o jsonpath='{.items[0].metadata.name}')

kubectl port-forward -n envoy-gateway-system "svc/${ENVOY_SERVICE}" 8080:80
```

Terminal chalu thevun `http://localhost:8080` browser madhye ughda. Ha local access aahe; internet-facing app endpoint nahi.

100 request cha sample (project madhil blue/green pages veglya markers ne olakhle jatat):

```bash
python3 - <<'PY'
from urllib.request import urlopen

blue = green = other = 0
for _ in range(100):
    body = urlopen("http://127.0.0.1:8080/").read().decode()
    if "BLUE VERSION V1" in body:
        blue += 1
    elif "YPP Fiber Broadband" in body:
        green += 1
    else:
        other += 1

print(f"100 requests: blue={blue}, green={green}, other={other}")
PY
```

Weights he proportional routing aahet; pratyek 100 requests madhye exact 25/75 milnyachi guarantee nahi. Sample motha kelyavar ratio sadharan 25/75 disel.

Rollout preview approve karun full promotion karaycha asel tar Argo Rollouts kubectl plugin install kara:

```bash
brew install argoproj/tap/kubectl-argo-rollouts
kubectl argo rollouts version
```

Mag:

```bash
kubectl argo rollouts promote bluegreen-app -n demo
```

Promotion nantar services/route status punha verify kara. `deployment/http-route.yaml` madhil weights manually set aahet; ya setup madhye Argo Rollouts Gateway API traffic-router plugin vaprat nahi.

## 10. Samanya samasya

| Samasya | Kay check karayche |
|---|---|
| Jenkins ECR push `403` | Jenkins IAM role account `288839812643` madhye aahe ka, ani `bluegreen` repo sathi push actions aahet ka |
| Pod `ImagePullBackOff` | `rollout.yaml` image account/tag ECR madhil image shi julte ka; node role la ECR read permission aahe ka |
| Jenkins manifest push `403` | Jenkins `git_hub` credential madhil PAT la repo `Contents: Read and write` aahe ka |
| `gatewayclass` resource type sapdat nahi | Envoy Gateway Helm install purna zala ka; Gateway API CRDs available aahet ka |
| Gateway `Programmed=False` | `kubectl describe gateway bluegreen-gateway -n demo` ani Envoy Gateway controller logs check kara |
| HTTPRoute `ResolvedRefs=False` | `bluegreen-active`/`bluegreen-preview` services `demo` namespace madhye aahet ka, port `80` aahe ka |
| Argo CD `OutOfSync` | Application automated sync enabled aahe ka; app refresh/sync status check kara |
| Argo CD health `Suspended` | Rollout manual preview/promotion pause var asu shakto; Rollout conditions ani pods tapaasa |
| Local page ughadat nahi | Port-forward terminal chalu aahe ka, Gateway `Programmed=True` aahe ka, donhi Services la endpoints aahet ka |

## Suraksha ani kharcha

- EKS control plane, EC2 nodes, ECR storage ani load balancers sathi AWS charges lagu hotat.
- Project app Gateway `ClusterIP` aahe; tyasathi nava public LoadBalancer tayar hot nahi. Argo CD service vegla aahe; tyacha `LoadBalancer` public asel tar tyacha access ani cost alag manage kara.
- Jenkins UI la HTTPS reverse proxy madhun expose kara; port `8080` sarva internet users sathi open thevu naka.
- AWS IAM access keys, GitHub PAT, Jenkins initial password kiwa kubeconfig secrets Git madhye commit karu naka.
- Jenkins la EKS cluster-admin denyachi garaj nahi; GitOps model madhye Argo CD cluster deployment karte.
