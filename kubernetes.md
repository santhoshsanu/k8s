# Evolution of Kubernetes

## Monolithic Applications

1. Most applications were **monolithic**, meaning all features (e.g., UI, business logic, database access) were packaged together into a single unit.
2. These applications ran on **bare metal servers** or **virtual machines** and were often hard to scale or update without restarting the whole system.

### Key Challenges of Monolithic Applications

3. **Tight Coupling** – All components are dependent, making changes risky and complex.  
4. **Limited Scalability** – You must scale the entire app even if only one part needs more resources.  
5. **Slow Deployment** – A small update requires redeploying the whole application.  
6. **Hard to Maintain** – Large codebase becomes difficult to manage, test, and onboard new developers.  

---

## Rise of Virtual Machines (VMs)

7. To improve isolation and server utilization, **Virtual Machines** became popular.  
8. VMs simulate an entire hardware system, allowing multiple OS instances to run on the same physical machine.  
   Tools like **VMware, Hyper-V, and AWS EC2** were widely used.

### Key Challenges of Virtual Machines

9. **Slow Boot Times** – VMs take minutes to start because they load entire operating systems.  
10. **High Resource Overhead** – Each VM has its own OS, which uses CPU, RAM, and storage.  
11. **Inefficient Scaling** – Creating new instances for scaling was resource-heavy and slow.  

---

## Rise of Containers

12. **Docker** was introduced in 2013, making containers lightweight, fast to start, and portable across environments.  
13. Developers began **containerizing applications** to ensure the same behavior in development, testing, and production.  
14. Containers run **isolated processes while sharing the same OS kernel** — reducing resource usage compared to VMs.

### Key Challenges of Containers

15. **Hard to Manage at Scale** – Running a few containers is easy, managing hundreds is hard.  
16. **No Built-in Orchestration** – No way to auto-scale, restart failed containers, or balance load.  
17. **Storage Issues** – Containers don’t keep data after they stop or move.  
18. **Networking Complexity** – Connecting containers across machines was not straightforward.
# Kubernetes

18. Google developed the orchestration system based on their internal experience with containers, written in **Go**, and named it **Kubernetes**. It was later made **open source**.
19. **Kubernetes (K8s)** is an open-source system for automating the **deployment, scaling, and management** of containerized applications.
20. Kubernetes creates a **cluster**, which is a combination of multiple nodes categorized as:

- **Worker Node (Node)**:  
  Where application workloads are executed.

- **Master Node (Control Plane)**:  
  Manages the cluster, schedules workloads, and maintains desired state.

---

## 21. Kubernetes Takes Care Of

- **Scaling Requirements** – Automatically scales applications based on resource usage or custom metrics.  
- **Failover** – Detects and replaces failed containers to ensure high availability.  
- **Deployment Patterns** – Supports rolling updates, blue/green deployments, and canary releases.

---

## 22. Kubernetes Provides

- **Service Discovery & Load Balancing** – Assigns DNS names and distributes traffic to healthy pods.  
- **Storage Orchestration** – Attaches persistent storage dynamically from cloud or on-prem backends.  
- **Automated Rollouts & Rollbacks** – Manages application version upgrades and rollbacks safely.  
- **Automated Bin Packing** – Efficiently schedules pods based on resource availability.  
- **Self-Healing** – Restarts failed containers and evicts unhealthy nodes automatically.  
- **Secret & Configuration Management** – Separates sensitive data and environment configs from application code.

---

## 23. Kubernetes in Cloud Providers

Kubernetes is widely adopted by major cloud providers:

- **Amazon Web Services (AWS)** – Elastic Kubernetes Service (**EKS**)  
- **Google Cloud Platform (GCP)** – Google Kubernetes Engine (**GKE**)  
- **Microsoft Azure** – Azure Kubernetes Service (**AKS**)

---

## 24. Cluster

A **Cluster** is a set of compute, storage, and networking resources managed by Kubernetes.  
It consists of:
- At least one **control plane (master node)**
- One or more **worker nodes**

The cluster allows distributed deployment, auto-scaling, and workload management.

---

## 25. Node

A **Node** is a physical or virtual machine within a Kubernetes cluster.

Types of nodes:
- **Master Node**: Provides core Kubernetes services and manages orchestration logic.  
- **Worker Node (Node)**: Runs the actual **application workloads** (pods/containers).
### Kubernetes Cluster Architecture:
![alt text](.\images\k8s-71.png)
# 26. Architecture Components

- **API Server** – Acts as the front door to the Kubernetes control plane, validating and processing REST requests from users and components.  
- **etcd** – A distributed key-value store used to store all cluster data, including configuration and state information.  
- **Controller Manager** – Monitors the state of the cluster and ensures the desired state is maintained by running various controllers.  
- **Scheduler** – Assigns newly created pods to suitable nodes based on resource availability and policy constraints.  
- **kubelet** – An agent that runs on each node to ensure that containers are running in a pod as expected.  
- **kube-proxy** – Manages networking for pods and services, handling request routing and network rules on each node.  
- **Container Runtime** – Executes containers on a node, pulling images and starting/stopping containers as needed.  
- **Containers** – The actual application workloads, packaged with all dependencies, running inside pods on nodes.

---

# 27. kubectl

`kubectl` is the **command-line interface (CLI)** used to interact with a Kubernetes cluster.  
It communicates with the Kubernetes **API Server** to:

- Deploy applications  
- Inspect and manage resources  
- Debug and troubleshoot  
- Apply configurations declaratively  

---

# 28. Key Features of kubectl

- **Deploy Applications** – Create and manage resources like pods, deployments, and services.  
- **Manage Cluster Resources** – View, update, and delete Kubernetes objects (pods, nodes, namespaces, etc.).  
- **Inspect Logs and Events** – Retrieve logs and events to help debug application and cluster issues.  
- **Apply Configurations** – Use declarative YAML files:  
  ```bash
  kubectl apply -f <file>.yaml

  # Creating EKS cluster

## Cluster role

29. Navigate to the IAM section in the AWS Console, select Roles, and then click on Create role.
![alt text](.\images\1.png)
30. Choose AWS service as the trusted identity type, and then select EKS as the use case.
![alt text](.\images\2.png)
31. Scroll down slightly and click on Next to proceed.
![alt text](.\images\3.png)
32. Select the policy listed below, then click on Next to continue.
![alt text](.\images\4.png)
33. The role name is automatically generated. Scroll down and click on Create role to finalize the creation of the cluster role.
![alt text](.\images\5.png)

## Node Role

34. To create the node role, choose AWS service as the trusted entity type, and select EC2 as the use case.
![alt text](.\images\6.png)
35. Attach the policies AmazonEKSWorkerNodePolicy, AmazonEC2ContainerRegistryReadOnly, and AmazonEKS_CNI_Policy.
![alt text](.\images\7.png)
36. Provide a name for the role.
![alt text](.\images\8.png)
37. Scroll down and click on Create role to finalize the creation of the node role.
![alt text](.\images\9.png)

## Create EKS Cluster

38. Go to the EKS section in the AWS Console and click on Create cluster.
![alt text](.\images\10.png)
39. Enter the name of the cluster, choose the Kubernetes version, and select the cluster IAM role and the node IAM role created earlier from the dropdown menus.
![alt text](.\images\11.png)
40. Select the desired VPC and subnets for your EKS cluster, scroll down slightly, and click on Create to launch the cluster.
![alt text](.\images\12.png)
## Add Node Group

41. Once the cluster is created, go to the Compute tab.
![alt text](.\images\13.png)
42. As shown in the image, click on Add node group in the Compute tab to begin creating a new node group for your EKS cluster.
![alt text](.\images\14.png)
43. Provide a name for the node group and select the previously created node IAM role from the dropdown.
![alt text](.\images\16.png)
44. Click on Next to proceed with the next steps of the node group configuration.
![alt text](.\images\17.png)
45. Select the appropriate AMI type, capacity type (e.g., On-Demand or Spot), and the desired instance type for your node group.
![alt text](.\images\18.png)
46. Under Node group compute configuration, set the desired size, maximum size, and minimum size for the node group.
![alt text](.\images\19.png)
47. Select the subnets where the nodes should be created, then click on Next to continue.
![alt text](.\images\20.png)
48. Review all the node group settings, scroll down, and click on Create to launch the node group.
![alt text](.\images\21.png)
## kubectl

49. `kubectl` is the command-line tool used to communicate with a Kubernetes cluster. It allows users to deploy applications, inspect and manage cluster resources (like pods, deployments, and services), and perform operations such as scaling, updating, or troubleshooting workloads. It works by sending commands to the Kubernetes API server, using the configuration details defined in the kubeconfig file.

## kubeconfig

50. The kubeconfig file is a configuration file used by kubectl to connect and authenticate with a Kubernetes cluster. It contains essential details like the cluster endpoint (API server URL), credentials (user tokens or certificates), and context (which combines a user, cluster, and namespace).

51. By default, this file is located at `~/.kube/config` on your local system. When you run a kubectl command, it reads this file to determine which cluster to connect to, as which user, and in which namespace. It also supports multiple clusters and user profiles, allowing you to switch between environments easily using `kubectl config use-context`.

## Update kubeconfig

52. Run the following command to configure access to your EKS cluster:

```
aws eks update-kubeconfig --region <region> --name <cluster_name>
```

The above command automatically updates your kubeconfig file with connection details for the specified EKS cluster, allowing you to use `kubectl` to manage that cluster.



# kubernetes workloads:
**Pod**:The most basic thing in Kubernetes is a Pod. A Pod runs one or more containers together. It’s like a small box that holds your app and runs it on a node. But we usually don’t use Pods alone—we use other things to manage them better.

**Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-first-pod
spec:
  containers:
    - name: my-container
      image: nginx
      ports:
        - containerPort: 80

```
![alt text](.\images\k8s-1.png)

**ReplicaSet**:A ReplicaSet helps make sure a certain number of the same Pods are always running. If a Pod crashes, the ReplicaSet will create a new one to replace it. But we don’t usually use ReplicaSets directly—we use something called a Deployment to handle that.

**Example:**
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: my-container
          image: nginx
          ports:
            - containerPort: 80
```
![alt text](.\images\k8s-2.png)

**Deployment**:A Deployment is one of the most common ways to run apps in Kubernetes. It keeps your app running, lets you easily update it, and even roll back if something goes wrong. You can also scale your app up or down by changing how many Pods it should run.

**Example**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: nginx-container
          image: nginx
          ports:
            - containerPort: 80
```
List all Deployments:
```bash
kubectl get deployments
```
Get details of a Deployment:
```bash
kubectl describe deployment <deployment name>
```
Check Pods created by the Deployment:
```bash
kubectl get pods -l app=myapp
```
Check rollout status:
```bash
kubectl rollout status deployment/<deployment name>
```
![alt text](.\images\k8s-3.png)

**DaemonSet**:A DaemonSet is used when you want the same Pod to run on every node in the cluster. For example, if you want to collect logs or monitor every machine, you can use a DaemonSet to do that.

**Example**:
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: my-daemonset
spec:
  selector:
    matchLabels:
      app: my-daemon
  template:
    metadata:
      labels:
        app: my-daemon
    spec:
      containers:
        - name: my-daemon-container
          image: busybox
          command: [ "sh", "-c", "while true; do echo DaemonSet running; sleep 30; done" ]
```
List DaemonSets:
```bash
kubectl get daemonsets
```
Describe DaemonSet details:
```bash
kubectl describe daemonset <deamonset name>
```
 List the Pods created by the DaemonSet:
 ```bash
 kubectl get pods -l app=my-daemon -o wide
```
View logs of a Pod:
```bash
kubectl logs <pod-name>
```
![alt text](.\images\k8s-4.png)

**Statefulset**:Sometimes you need apps that remember data and have a fixed identity—like a database. For that, Kubernetes gives us a StatefulSet. It gives each Pod a fixed name and storage so it doesn’t lose data or get confused about which one it is.

1.StatefulSets also create Pods one at a time, in order. For example, Pod 0 must be ready before Pod 1 is created. When shutting down, the reverse happens—1 terminates before 0.

2.This order guarantees that distributed systems that need to start in sequence (like Kafka or Elasticsearch) can be safely and predictably deployed.

**Persistent Volume (PV) and Persistent Volume Claim (PVC)**:
3.StatefulSets usually work together with persistent storage, so each Pod has its own disk space that is not lost after restart. This is where PV and PVC come in.

4.Persistent Volume (PV): A piece of storage in the cluster (like EBS, local disk, NFS) provided by the admin. Think of it like a physical disk.

5.Persistent Volume Claim (PVC): A request by a user (or Pod) to use a PV. It's like saying, "I need 1Gi of storage, with read/write access."

6.When a StatefulSet is created, it uses something called volumeClaimTemplates to automatically create a separate PVC for each Pod. For example, myapp-0 will get www-myapp-0, and myapp-1 will get www-myapp-1
Each PVC will be bound to its own PV, giving every Pod its own private storage that survives Pod restarts or rescheduling.
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: my-statefulset
spec:
  serviceName: "nginx"
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
          volumeMounts:
            - name: www
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: www
      spec:
        accessModes: [ "ReadWriteOnce" ]
        resources:
          requests:
            storage: 1Gi
```
List the Statefulsets:
```bash
kubectl get statefulsets
```
 Describe StatefulSet:
 ```bash
 kubectl describe statefulset <statefulset name>
 ```
 Check Pods with their stable names:
 ```bash
 kubectl get pods -l app=nginx
```
 Check associated PVCs:
 ```bash
 kubectl get pvc
```
![alt text](.\images\k8s-5.png)

**Job**:If you just want to run a one-time task, like backing up a database or sending a report, you can use a Job. It will run your task and then stop when it’s done.

**Example**:
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hello-job
spec:
  template:
    spec:
      containers:
        - name: hello
          image: busybox
          command: ["echo", "Hello from Kubernetes Job!"]
      restartPolicy: Never
  backoffLimit: 2
```
 Check Job status:
 ```bash
 kubectl get jobs
```
View the logs:
```bash
kubectl logs <pod-name>
```
Check the Pod created by the Job:
```bash
kubectl get pods
```
![alt text](.\images\k8s-6.png)

**Cronjob**:Extending Jobs, CronJobs allow you to run Jobs on a fixed schedule, similar to the Linux cron system. You can use CronJobs to run periodic tasks like nightly backups, cleanup jobs, or scheduled report generation.

**Example**:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello-cronjob
spec:
  schedule: "*/1 * * * *"   # Runs every 1 minute
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: hello
              image: busybox
              command: ["echo", "Hello from CronJob!"]
          restartPolicy: OnFailure
```
 Check the CronJob:
 ```bash
 kubectl get cronjobs
```
Wait 1-2 minutes, then list the Jobs it created:
```bash
kubectl get jobs
```
View the logs of one of the Pods:
```bash
kubectl logs <pod-name>
```
![alt text](.\images\k8s-7.png)

**Service**:In Kubernetes, a Service is an abstraction that defines a stable way to access Pods, even though Pods may come and go or change IP addresses. Services provide a consistent IP and DNS name, and they load balance traffic across multiple Pods.

Services select Pods using labels (selector:).They get a virtual IP address (ClusterIP) inside the cluster.kube-proxy runs on each node and configures routing rules.When traffic hits the Service IP, kube-proxy forwards it to one of the matched Pods.

This is the basic Nginx application.We can use this example for testing all types of services.
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: nginx-container
          image: nginx
          ports:
            - containerPort: 80
```

**Types of Services in Kubernetes**:
1. ClusterIP (Default):
This is the default Service type in Kubernetes. It exposes the Service internally within the cluster—other Pods can access it, but users from outside the cluster cannot. It's commonly used for backend services, like when a frontend needs to talk to a backend or a database.

**Example**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-clusterip-service
spec:
  selector:
    app: myapp # this hsould match with label of pod
  ports:
    - port: 80
      targetPort: 8080
```
Get the Service:
```bash
kubectl get svc
```
![alt text](.\images\k8s-8.png)
2.NodePort:
A NodePort Service exposes your application on a static port on every node's IP address. You can access it externally using NodeIP:NodePort. This is useful for quick access during testing or when not using a cloud LoadBalancer.

**Example**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-nodeport-service
spec:
  type: NodePort
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30007
```
![alt text](.\images\k8s-9.png)
3.LoadBalancer:
This type works in cloud environments like AWS or GCP. It creates an external load balancer that routes traffic to your Service. It’s the easiest way to expose an application publicly in the cloud, especially for production apps or APIs.

**Example**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-loadbalancer-service
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 8080
```
![alt text](.\images\k8s-10.png)
To Access the application open any browser and type:
```bash
http://<External-IP>
```
4.ExternalName:This special type doesn’t route traffic to Pods. Instead, it returns a CNAME (DNS alias) to an external DNS name like example.com. It’s useful when your Pods need to reach an external service such as a managed database.

**Example**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-external-service
spec:
  type: ExternalName
  externalName: example.com
```
**Annotations**:
Annotations are key-value pairs that you can attach to any Kubernetes object (like Pods, Services, Deployments, etc.) to store extra metadata.
Unlike labels (which are used for selection and grouping), annotations are meant for informational purposes — for tools, automation, and humans to use.

**Example Use Cases for Annotations**:
1.Storing the last modified timestamp of a resource.
2.Adding external documentation links or notes.
3.Used by tools like Ingress controllers, service meshes, and monitoring agents.
4.Used to pass config values to cloud controllers (like service.beta.kubernetes.io/aws-load-balancer-type).

**Example**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-loadbalancer
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"   # tells AWS to use NLB instead of ELB
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
```
Add or Edit Annotations:

```bash
kubectl annotate deployment myapp team=dev
```
```bash
kubectl annotate deployment myapp team=qa --overwrite
```
# Ingress
Ingress in Kubernetes is a resource that manages external access to services within a cluster, typically HTTP or HTTPS traffic. It allows you to define rules for routing traffic to different services based on URL paths, hostnames, or other criteria, without exposing multiple services to the outside world directly. Essentially, Ingress acts as a gateway that directs incoming requests to the appropriate services within the cluster.

**Why Ingress**:
Imagine you run multiple web applications (e.g., a blog, an e-commerce site, and an API) on the same Kubernetes cluster. Without Ingress, you’d need to expose each service with its own LoadBalancer or NodePort, which can be expensive and complex to manage. Ingress simplifies this by allowing you to route traffic to the correct service based on the URL path or hostname, all under a single external IP address.

Ingress doesn’t directly handle traffic — it needs an Ingress Controller, which is a tool (like NGINX or AWS ALB Ingress Controller) that watches the Ingress rules and routes the traffic properly.

Ingress also supports TLS, so you can handle HTTPS traffic. You just need a certificate, which can be provided by:

AWS ACM (for ALB Ingress),
cert-manager with Let’s Encrypt (for NGINX Ingress)

**Common Ingress Controllers**:
1.NGINX Ingress Controller (popular for most use cases).
2.AWS ALB Ingress Controller (great for EKS).
3.Traefik, HAProxy, etc.

**Installing steps AWS ALB Ingress Controller**:


1.Navigate to the cluster you created, click on the Overview tab, and copy the OpenID Connect provider URL.
![alt text](.\images\k8s-11.png)
2.Go to the IAM section in the AWS Console and click on Identity providers.
![alt text](.\images\k8s-12.png)
3.Click on Add provider to begin setting up a new identity provider.
![alt text](.\images\k8s-13.png)
4.Select OpenID Connect as the provider type, paste the OpenID Connect provider URL from your cluster into the Provider URL field, set the Audience to "sts.amazonaws.com", and then click on Add provider to complete the setup.
![alt text](.\images\k8s-14.png)
5.To create a new IAM policy, go to the IAM section in the AWS Management Console and click on Policies under Access management. Then, click the Create policy button.
![alt text](.\images\k8s-15.png)
6.In the policy creation wizard, select the JSON tab, then paste the following policy into the policy editor to define the required permissions.
```jason
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "iam:CreateServiceLinkedRole"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:AWSServiceName": "elasticloadbalancing.amazonaws.com"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeAccountAttributes",
                "ec2:DescribeAddresses",
                "ec2:DescribeAvailabilityZones",
                "ec2:DescribeInternetGateways",
                "ec2:DescribeVpcs",
                "ec2:DescribeVpcPeeringConnections",
                "ec2:DescribeSubnets",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeInstances",
                "ec2:DescribeNetworkInterfaces",
                "ec2:DescribeTags",
                "ec2:GetCoipPoolUsage",
                "ec2:DescribeCoipPools",
                "ec2:GetSecurityGroupsForVpc",
                "ec2:DescribeIpamPools",
                "ec2:DescribeRouteTables",
                "elasticloadbalancing:DescribeLoadBalancers",
                "elasticloadbalancing:DescribeLoadBalancerAttributes",
                "elasticloadbalancing:DescribeListeners",
                "elasticloadbalancing:DescribeListenerCertificates",
                "elasticloadbalancing:DescribeSSLPolicies",
                "elasticloadbalancing:DescribeRules",
                "elasticloadbalancing:DescribeTargetGroups",
                "elasticloadbalancing:DescribeTargetGroupAttributes",
                "elasticloadbalancing:DescribeTargetHealth",
                "elasticloadbalancing:DescribeTags",
                "elasticloadbalancing:DescribeTrustStores",
                "elasticloadbalancing:DescribeListenerAttributes",
                "elasticloadbalancing:DescribeCapacityReservation"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "cognito-idp:DescribeUserPoolClient",
                "acm:ListCertificates",
                "acm:DescribeCertificate",
                "iam:ListServerCertificates",
                "iam:GetServerCertificate",
                "waf-regional:GetWebACL",
                "waf-regional:GetWebACLForResource",
                "waf-regional:AssociateWebACL",
                "waf-regional:DisassociateWebACL",
                "wafv2:GetWebACL",
                "wafv2:GetWebACLForResource",
                "wafv2:AssociateWebACL",
                "wafv2:DisassociateWebACL",
                "shield:GetSubscriptionState",
                "shield:DescribeProtection",
                "shield:CreateProtection",
                "shield:DeleteProtection"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:RevokeSecurityGroupIngress"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:CreateSecurityGroup"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:CreateTags"
            ],
            "Resource": "arn:aws:ec2:*:*:security-group/*",
            "Condition": {
                "StringEquals": {
                    "ec2:CreateAction": "CreateSecurityGroup"
                },
                "Null": {
                    "aws:RequestTag/elbv2.k8s.aws/cluster": "false"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:CreateTags",
                "ec2:DeleteTags"
            ],
            "Resource": "arn:aws:ec2:*:*:security-group/*",
            "Condition": {
                "Null": {
                    "aws:RequestTag/elbv2.k8s.aws/cluster": "true",
                    "aws:ResourceTag/elbv2.k8s.aws/cluster": "false"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "ec2:AuthorizeSecurityGroupIngress",
                "ec2:RevokeSecurityGroupIngress",
                "ec2:DeleteSecurityGroup"
            ],
            "Resource": "*",
            "Condition": {
                "Null": {
                    "aws:ResourceTag/elbv2.k8s.aws/cluster": "false"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:CreateLoadBalancer",
                "elasticloadbalancing:CreateTargetGroup"
            ],
            "Resource": "*",
            "Condition": {
                "Null": {
                    "aws:RequestTag/elbv2.k8s.aws/cluster": "false"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:CreateListener",
                "elasticloadbalancing:DeleteListener",
                "elasticloadbalancing:CreateRule",
                "elasticloadbalancing:DeleteRule"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:AddTags",
                "elasticloadbalancing:RemoveTags"
            ],
            "Resource": [
                "arn:aws:elasticloadbalancing:*:*:targetgroup/*/*",
                "arn:aws:elasticloadbalancing:*:*:loadbalancer/net/*/*",
                "arn:aws:elasticloadbalancing:*:*:loadbalancer/app/*/*"
            ],
            "Condition": {
                "Null": {
                    "aws:RequestTag/elbv2.k8s.aws/cluster": "true",
                    "aws:ResourceTag/elbv2.k8s.aws/cluster": "false"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:AddTags",
                "elasticloadbalancing:RemoveTags"
            ],
            "Resource": [
                "arn:aws:elasticloadbalancing:*:*:listener/net/*/*/*",
                "arn:aws:elasticloadbalancing:*:*:listener/app/*/*/*",
                "arn:aws:elasticloadbalancing:*:*:listener-rule/net/*/*/*",
                "arn:aws:elasticloadbalancing:*:*:listener-rule/app/*/*/*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:ModifyLoadBalancerAttributes",
                "elasticloadbalancing:SetIpAddressType",
                "elasticloadbalancing:SetSecurityGroups",
                "elasticloadbalancing:SetSubnets",
                "elasticloadbalancing:DeleteLoadBalancer",
                "elasticloadbalancing:ModifyTargetGroup",
                "elasticloadbalancing:ModifyTargetGroupAttributes",
                "elasticloadbalancing:DeleteTargetGroup",
                "elasticloadbalancing:ModifyListenerAttributes",
                "elasticloadbalancing:ModifyCapacityReservation",
                "elasticloadbalancing:ModifyIpPools"
            ],
            "Resource": "*",
            "Condition": {
                "Null": {
                    "aws:ResourceTag/elbv2.k8s.aws/cluster": "false"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:AddTags"
            ],
            "Resource": [
                "arn:aws:elasticloadbalancing:*:*:targetgroup/*/*",
                "arn:aws:elasticloadbalancing:*:*:loadbalancer/net/*/*",
                "arn:aws:elasticloadbalancing:*:*:loadbalancer/app/*/*"
            ],
            "Condition": {
                "StringEquals": {
                    "elasticloadbalancing:CreateAction": [
                        "CreateTargetGroup",
                        "CreateLoadBalancer"
                    ]
                },
                "Null": {
                    "aws:RequestTag/elbv2.k8s.aws/cluster": "false"
                }
            }
        },
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:RegisterTargets",
                "elasticloadbalancing:DeregisterTargets"
            ],
            "Resource": "arn:aws:elasticloadbalancing:*:*:targetgroup/*/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "elasticloadbalancing:SetWebAcl",
                "elasticloadbalancing:ModifyListener",
                "elasticloadbalancing:AddListenerCertificates",
                "elasticloadbalancing:RemoveListenerCertificates",
                "elasticloadbalancing:ModifyRule",
                "elasticloadbalancing:SetRulePriorities"
            ],
            "Resource": "*"
        }
    ]
}
```
![alt text](.\images\k8s-16.png)
7.Click on Next to proeed with other steps.
![alt text](.\images\k8s-17.png)
8.Enter a name for your policy, then scroll down slightly and click on Create policy to finalize and save it.
![alt text](.\images\k8s-18.png)
9.In the IAM console, click on Roles from the sidebar, then click on Create role to begin setting up a new IAM role.
![alt text](.\images\k8s-19.png)
10.Select Web identity as the trusted entity type, then choose the Identity provider and Audience from the dropdown menus using the values you created in the previous step.
![alt text](.\images\k8s-20.png)
11.In the condition section, choose the Key ending with :sub, set the Condition to StringEquals, and enter your service account as the Value (e.g,system:serviceaccount:kube-system:aws-load-balancer-controller). Then click Next to proceed.
![alt text](.\images\k8s-21.png)
12.Select the policy you created earlier from the list, then click Next to continue to the next step.
![alt text](.\images\k8s-22.png)
13.Provide a descriptive name for the role that reflects its purpose.
![alt text](.\images\k8s-23.png)
14.After naming the role, scroll down and click on Create role to finalize and create the IAM role.
![alt text](.\images\k8s-24.png)
15.Copy the arn of the role 
![alt text](.\images\k8s-27.png)
16.Create ServiceAccount with below yaml file. paste the arn of role created.
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: aws-load-balancer-controller
  namespace: kube-system
  annotations:
    eks.amazonaws.com/role-arn: <Role arn>
```
![alt text](.\images\k8s-28.png)
17.Add the eks-charts Helm chart repository. 
```bash
helm repo add eks https://aws.github.io/eks-charts
```
18.Update your local repo to make sure that you have the most recent charts.
```bash
helm repo update eks
```
19.Install the AWS Load Balancer Controller using helm
```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=<name of ServiceAccount> \
  --version 1.13.0
  ```
![alt text](.\images\k8s-29.png)
20.Verify that the controller is installed
```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
```
![alt text](.\images\k8s-30.png)
**Installing Nginx Ingress Controller**:

1. Create Namespace:
```bash
kubectl create namespace ingress-nginx
```
2.Apply the Official NGINX Ingress Controller YAML
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/aws/deploy.yaml
```
![alt text](.\images\k8s-31.png)
3.Verify the Ingress Controller Pods
```bash
kubectl get pods -n ingress-nginx
```
![alt text](.\images\k8s-32.png)
Check the Service
```bash
kubectl get svc -n ingress-nginx
```
**Example**:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/backend-protocol: HTTP
    alb.ingress.kubernetes.io/subnets: <subnet-id1>,<subnet-id2> # <-- Replace with actual subnet IDs
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-service
                port:
                  number: 80
```
![alt text](.\images\k8s-34.png)
To Access Application open any browser and type
```bash
http://<ADDRESS>
```
![alt text](.\images\k8s-35.png)
# ConfigMaps
A ConfigMap is a Kubernetes object used to store non-sensitive configuration data such as key-value pairs, environment variables, or entire configuration files. It's useful for separating configuration from application code, making your app more portable and easier to update.
**Use Cases**:
1.Store app configuration settings
2.Inject environment variables
3.Mount as config files into pods
4.Share configs across multiple pods

**Example1**:Create a ConfigMap from Literal Values
```bash
kubectl create configmap my-config --from-literal=APP_MODE=production --from-literal=APP_VERSION=1.0
```
Check it:
```bash
kubectl get configmap my-config -o yaml
```
![alt text](.\images\k8s-36.png)
**YAML Example**: ConfigMap Definition
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-app-config
data:
  APP_MODE: "development"
  APP_VERSION: "1.2.3"
```
**Using ConfigMap in a Pod (Environment Variables)**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-env-demo
spec:
  containers:
  - name: demo-container
    image: nginx
    env:
    - name: APP_MODE
      valueFrom:
        configMapKeyRef:
          name: my-app-config
          key: APP_MODE
```
**Using ConfigMap as a Volume**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-volume-demo
spec:
  containers:
  - name: demo-container
    image: nginx
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: my-app-config
```
Then the contents of the ConfigMap will appear as files under /etc/config.

**full example with kubectl, pod, and verification steps to test it in your cluster**:
Create a ConfigMap YAML:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
data:
  APP_MODE: "production"
  APP_VERSION: "1.0.0"
```
```bash
kubectl apply -f my-configmap.yaml
```
Check it:
```bash
kubectl get configmap my-config -o yaml
```
Use ConfigMap in a Pod as Environment Variables:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sh", "-c", "env && sleep 3600"]
    env:
    - name: APP_MODE
      valueFrom:
        configMapKeyRef:
          name: my-config
          key: APP_MODE
    - name: APP_VERSION
      valueFrom:
        configMapKeyRef:
          name: my-config
          key: APP_VERSION
```
```bash
kubectl apply -f my-pod.yaml
```
Verify the Environment Variables:

Check if the pod is running:
```bash
kubectl get pods
```
Then exec into the pod and check the environment:
```bash
kubectl exec -it configmap-demo -- sh
```
You should see:
```nginx
production
1.0.0
```
![alt text](.\images\k8s-37.png)
**ConfigMap as Volume Example**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config-volume
data:
  app.properties: |
    APP_MODE=staging
    APP_VERSION=2.1.0
```
Create it:
```bash
kubectl apply -f configmap-volume.yaml
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-volume-demo
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sh", "-c", "cat /etc/config/app.properties && sleep 3600"]
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
  volumes:
  - name: config-volume
    configMap:
      name: my-config-volume
```
Apply it:
```bash
kubectl apply -f volume-pod.yaml
```
**Verify the Mounted File:**
Wait for the pod to run, then:
```bash
kubectl exec -it configmap-volume-demo -- sh
cat /etc/config/app.properties
```
Expected output:
```ini
APP_MODE=staging
APP_VERSION=2.1.0
```
![alt text](.\images\k8s-38.png)

# Secrets
In Kubernetes, a Secret is an object used to store sensitive data such as passwords, tokens, SSH keys, or certificates. Storing this data in a Secret is more secure and flexible than putting it directly in a Pod definition or container image.

types:
1. Opaque Secret (Default):
Stores any key-value pair, base64-encoded.
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
type: Opaque
data:
  username: YWRtaW4=     # base64 for 'admin'
  password: MWYyZDFlMmU2N2Rm  # base64 for '1f2d1e2e67df'
```
2.kubernetes.io/dockerconfigjson:
Used to pull images from a private Docker registry.
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: regcred
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: <base64-encoded-json>
```
You can create it with:
```bash
kubectl create secret docker-registry regcred \
  --docker-username=<username> --docker-password=<password> \
  --docker-email=<email> --docker-server=<registry>
```
 3.kubernetes.io/tls:
 Stores a TLS certificate and private key.
 ```yaml
 apiVersion: v1
kind: Secret
metadata:
  name: tls-secret
type: kubernetes.io/tls
data:
  tls.crt: <base64-encoded-cert>
  tls.key: <base64-encoded-key>
```
Or create it via:
```bash
kubectl create secret tls tls-secret \
  --cert=path/to/tls.crt --key=path/to/tls.key
```
4.kubernetes.io/basic-auth:
Stores a basic username and password.
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: basic-auth
type: kubernetes.io/basic-auth
stringData:
  username: admin
  password: secret123
```
5.kubernetes.io/ssh-auth:
Stores SSH private key data.
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ssh-key-secret
type: kubernetes.io/ssh-auth
data:
  ssh-privatekey: <base64-encoded-private-key>
```
**Example**:
Secret YAML:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
type: Opaque
stringData:
  username: admin
  password: secret123
```
```bash
kubectl apply -f my-secret.yaml
```
 Deployment YAML:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secret-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: secret-app
  template:
    metadata:
      labels:
        app: secret-app
    spec:
      containers:
        - name: mycontainer
          image: nginx
          command: ["/bin/sh", "-c"]
          args: ["sleep 3600"]
          env:
            - name: USERNAME
              valueFrom:
                secretKeyRef:
                  name: my-secret
                  key: username
            - name: PASSWORD
              valueFrom:
                secretKeyRef:
                  name: my-secret
                  key: password
          volumeMounts:
            - name: secret-volume
              mountPath: "/etc/secret"
              readOnly: true
      volumes:
        - name: secret-volume
          secret:
            secretName: my-secret
```
```bash
kubectl apply -f secret-deployment.yaml
```
 Test the Secret in Pods:
 Get a Pod name:
 ```bash
 kubectl get pods -l app=secret-app
```
```bash
kubectl exec -it <pod-name> -- /bin/sh
```
Inside the Pod:
```bash
echo $USERNAME
echo $PASSWORD
cat /etc/secret/username
cat /etc/secret/password
```
You should see:
```nginx
admin
secret123
```
![alt text](.\images\k8s-39.png)
# Kubernetes Scheduling and Placement:
Here are the types of Kubernetes Scheduling and Placement:


**Node Selector**:nodeSelector is the simplest form of node selection constraint in Kubernetes. It allows you to assign a Pod to a specific node (or group of nodes) by using labels. When a Pod is created with a nodeSelector, Kubernetes scheduler places that Pod only on nodes that match the label.

This is useful when you want certain workloads to run only on nodes with special capabilities like GPU, SSD, or a specific zone.

**Example**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-on-ssd
spec:
  containers:
  - name: nginx
    image: nginx
  nodeSelector:
    disktype: ssd
```

This tells Kubernetes to only place this Pod on a node that has the label disktype=ssd.
Testing Commands:

Label a node::
```bash
kubectl get nodes
kubectl label nodes <node-name> disktype=ssd
```
Apply the Pod YAML:
```bash
kubectl apply -f pod.yaml
```
Check where the Pod is scheduled:
```bash
kubectl get pod nginx-on-ssd -o wide
```
To test failure case (if no node has label):
```bash
kubectl label nodes <node-name> disktype-
```
Then reapply the pod. It will stay in Pending state:
```bash
kubectl delete pod nginx-on-ssd
kubectl apply -f nginx-node-selector.yaml
kubectl describe pod nginx-on-ssd
```
You’ll see a scheduling error because no node matches the selector.
![alt text](.\images\k8s-40.png)
![alt text](.\images\k8s-41.png)

**Pod Affinity**:Pod Affinity allows you to schedule a Pod on the same node (or close) to another Pod based on labels. This is helpful for workloads that benefit from being co-located, such as web and cache servers.

**Example**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: with-pod-affinity
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - web
          topologyKey: kubernetes.io/hostname
  containers:
    - name: nginx
      image: nginx
```
**topologyKey: kubernetes.io/hostname** means it tries to place this Pod on the same node as the matched Pod.
Testing Commands for Pod Affinity:
Create the base Pod:
```bash
kubectl run base-pod --image=nginx --labels=app=web
```
Apply the Pod with affinity:
```bash
kubectl apply -f with-pod-affinity.yaml
```
Verify if they are on the same node:
```bash
kubectl get pod -o wide
```
Check the NODE column — both should be on the same node.
![alt text](.\images\k8s-42.png)
**Pod Anti-Affinity**:Pod Anti-Affinity ensures that a Pod is not scheduled on the same node (or topology) as other Pods with a matching label. Use this for high availability (e.g., don't put all replicas on one node).
**Example**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: with-pod-anti-affinity
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
              - key: app
                operator: In
                values:
                  - web
          topologyKey: kubernetes.io/hostname
  containers:
    - name: nginx
      image: nginx
```
This ensures it won't schedule on a node that has another Pod with label app=web.
Testing Pod Anti-Affinity:
```bash
kubectl run base-pod --image=nginx --labels=app=web
```
Apply anti-affinity Pod:
```bash 
kubectl apply -f with-pod-anti-affinity.yaml
```
Check scheduling:
```bash
kubectl get pod -o wide
```
It will schedule on a different node, or stay in Pending if no such node exists.
![alt text](.\images\k8s-43.png)

**Node Affinity**:nodeAffinity is a more expressive and flexible way to control which nodes your Pods can be scheduled on, compared to nodeSelector. It uses label selectors and supports:

**requiredDuringSchedulingIgnoredDuringExecution**: Mandatory rules for scheduler.

**preferredDuringSchedulingIgnoredDuringExecution**: Soft preferences, not strict.

**Example**:
**Pod YAML with requiredDuringSchedulingIgnoredDuringExecution**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-affinity-pod
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: zone
            operator: In
            values:
            - east
  containers:
    - name: nginx
      image: nginx
```
This Pod will only run on nodes labeled zone=east.
Testing Commands:
Label your node:
```bash
kubectl label nodes <your-node-name> zone=east
```
Apply the Pod YAML:
```bash
kubectl apply -f node-affinity-pod.yaml
```
Check which node it was scheduled to:
```bash
kubectl get pod node-affinity-pod -o wide
```
![alt text](.\images\k8s-44.png)
**YAML Example with preferredDuringSchedulingIgnoredDuringExecution**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: preferred-node-affinity
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: zone
            operator: In
            values:
            - east
  containers:
    - name: nginx
      image: nginx
```
This Pod prefers zone=east nodes but can fall back to others if none are available.

Remove the label
```bash
kubectl label nodes <your-node-name> zone-
```
Apply the file
```bash
kubectl apply -f node-affinity-pod.yaml
```
Check it
```bash
kubectl describe pod node-affinity-pod
```
![alt text](.\images\k8s-45.png)

**Taints and Tolerations**:

**Taints** are applied to nodes and say: "Do not schedule Pods here unless they tolerate this condition.

**Tolerations** are applied to Pods and allow them to ignore specific taints on nodes.
This mechanism is used to repel general workloads from special-purpose nodes (like GPU nodes, infra nodes, etc.) unless explicitly allowed.

**Example**:
 Pod YAML Without Toleration 
 ```yaml
 apiVersion: v1
kind: Pod
metadata:
  name: no-toleration-pod
spec:
  containers:
    - name: nginx
      image: nginx
```
Apply a Taint to the Node
```bash
kubectl taint nodes <node-name> key=value:NoSchedule
```
Apply file:
```bash
kubectl apply -f no-toleration-pod.yaml
```
check it:
```bash
kubectl describe pod no-toleration-pod
```
You’ll see the Pod is in Pending due to the taint.
![alt text](.\images\k8s-46.png)
![alt text](.\images\k8s-47.png)
Pod YAML With Toleration (Schedules Successfully)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: toleration-pod
spec:
  tolerations:
  - key: "env"
    operator: "Equal"
    value: "prod"
    effect: "NoSchedule"
  containers:
    - name: nginx
      image: nginx
```
![alt text](.\images\k8s-48.png)

# Autoscalar
**HorizontalPodAutoscaler**:
HorizontalPodAutoscaler (HPA) automatically increases or decreases the number of Pods in a Deployment (or StatefulSet, etc.) based on CPU, memory, or custom metrics.

Metrics Server must be running (used by HPA to get CPU/memory metrics).

Install Metrics Server
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```
Verify:
```bash
kubectl get deployment metrics-server -n kube-system
```
**Example**:

Deploy a Sample App (with CPU requests)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hpa-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hpa-demo
  template:
    metadata:
      labels:
        app: hpa-demo
    spec:
      containers:
      - name: hpa-demo
        image: k8s.gcr.io/hpa-example
        resources:
          requests:
            cpu: 100m
          limits:
            cpu: 200m
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: hpa-demo
spec:
  selector:
    app: hpa-demo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP

```
Apply:
```bash
kubectl apply -f hpa-deployment.yaml
```
Create HPA Object
Create hpa.yaml:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-demo
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hpa-demo
  minReplicas: 1
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```
Apply:
```bash
kubectl apply -f hpa.yaml
```
Generate CPU Load
Run a busybox pod to create load:
```bash
kubectl run -i --tty busybox --image=busybox --restart=Never -- sh
```
Then run:
```bash
while true; do wget -q -O- http://hpa-demo; done
```
Watch HPA Scaling
Check HPA status:
```bash
kubectl get hpa
```
Watch pod scaling:
```bash
kubectl get pods -l app=hpa-demo -w
```
![alt text](.\images\k8s-49.png)
![alt text](.\images\k8s-50.png)

**VPA**:Vertical Pod Autoscaler (VPA) automatically adjusts a pod’s CPU and memory requests/limits based on actual usage over time. Unlike HPA, it doesn’t scale the number of pods, but instead tunes individual pod resources.

It’s ideal for:

  Background or batch jobs

  Services with stable load

  Improving resource efficiency

**Example**:

Install the VPA components

Clone the repository:
```bash
  git clone https://github.com/kubernetes/autoscaler.git
  cd autoscaler/vertical-pod-autoscaler
```
Run the installation script:
```bash
  ./hack/vpa-up.sh
```
Verify the installation:
```bash
  kubectl get pods -n kube-system | grep vpa
```
Deploy a test workload
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vpa-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: vpa-demo
  template:
    metadata:
      labels:
        app: vpa-demo
    spec:
      containers:
      - name: nginx
        image: nginx
        resources:
          requests:
            memory: "50Mi"
            cpu: "50m"
          limits:
            memory: "100Mi"
            cpu: "100m"
---
apiVersion: v1
kind: Service
metadata:
  name: vpa-demo
spec:
  selector:
    app: vpa-demo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```
Create the VPA resource
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: vpa-demo
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: vpa-demo
  updatePolicy:
    updateMode: "Auto"
```
You can also use updateMode: "Off" to just view recommendations without applying them.

Let it gather metrics

Wait 5–10 minutes. You can simulate some load if you want using:
```bash
kubectl exec -it $(kubectl get pod -l app=vpa-demo -o jsonpath='{.items[0].metadata.name}') -- sh
```
Inside the pod:
```bash
while true; do echo "ping" > /dev/null; done
```
This will keep the CPU active for testing.

Check VPA recommendations
```bash
kubectl describe vpa vpa-demo
```
Look for this section:
```yaml
Recommendations:
  Container Name: nginx
  Lower Bound:
    Cpu:     25m
    Memory:  30Mi
  Target:
    Cpu:     65m
    Memory:  90Mi
  Upper Bound:
    Cpu:     120m
    Memory:  130Mi
```
If VPA is in Auto mode, it will evict and recreate pods using these new values.

Verify updated pod

After the pod restarts, check the new resource requests:
```bash
kubectl get pod -l app=vpa-demo -o jsonpath='{.items[*].spec.containers[*].resources}'
```
![alt text](.\images\k8s-51.png)
![alt text](.\images\k8s-52.png)

**Cluster Autoscaler**:Cluster Autoscaler is a Kubernetes component that automatically adds or removes EC2 nodes in your EKS cluster based on pending pods that cannot be scheduled due to resource constraints. It adjusts the size of your Auto Scaling Group (ASG) dynamically to match the workload.

If pods are pending (due to insufficient CPU/memory), Cluster Autoscaler increases the node count.

If nodes are underutilized and the pods can be scheduled elsewhere, it terminates those nodes (scale down).


# kubernetes Security:

**Authentication**:Authentication is the process of verifying who you are (user, service account, or API client).

EKS uses IAM to authenticate users.

Update kubeconfig with your IAM identity.
```bash
aws eks update-kubeconfig --region ap-south-1 --name my-cluster
```
Test:
```bash
kubectl get svc
```

**Authorization**:Authorization determines what you can do after you're authenticated. Kubernetes uses RBAC (Role-Based Access Control) by default.

**Example**:

Creating RBAC for Access Control
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
```
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: ServiceAccount
  name: dev-user
  namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```
```bash
kubectl apply -f role.yaml
kubectl apply -f rolebinding.yaml
```
You can impersonate the service account and check access:
```bash
kubectl auth can-i list pods --as=system:serviceaccount:default:dev-user
```
Output:
```bash
yes
```
Now try something not allowed:
```bash
kubectl auth can-i delete pods --as=system:serviceaccount:default:dev-user
```
```nginx
no
```
![alt text](.\images\k8s-53.png)
**Network Policies**:A NetworkPolicy in Kubernetes is a way to control the traffic flow between Pods, or between Pods and other network endpoints. It acts like a firewall within the Kubernetes cluster. Network policies are implemented by the network plugin (e.g., Calico, Cilium) — so they only work if the plugin supports them.

By default, all traffic is allowed between pods in Kubernetes. Once any NetworkPolicy is applied to a pod, only the traffic explicitly allowed will be accepted.

By default EKS doesn't support network policy 

Enabling networkpolicy:

1.Click on the cluster name  in the EKS Clusters list. This opens the cluster overview page, where you can view and manage configuration, node groups, networking, workloads, logging, and more.
![alt text](.\images\k8s-54.png)
2.Navigate to the Add-ons tab to manage or view installed EKS add-ons.
![alt text](.\images\k8s-55.png)
3.Scroll down a bit.Click on the Amazon VPC CNI link under the Add-ons tab. 
![alt text](.\images\k8s-56.png)
4.On the vpc-cni add-on detail page, click the Edit button to modify the configuration 
![alt text](.\images\k8s-57.png)
5.In the Edit configuration section of the VPC CNI add-on, the JSON value {"enableNetworkPolicy": "true"} was provided to enable Kubernetes NetworkPolicy support within the EKS cluster.
![alt text](.\images\k8s-58.png)
6.After setting the configuration value to {"enableNetworkPolicy": "true"}.Click on Save to save the changes.
![alt text](.\images\k8s-59.png)
7. Wait for few minutes for VPC CNI to be updated.
![alt text](.\images\k8s-60.png)






**Exampl**:

Restricting Pod Ingress with NetworkPolicy

Create a Namespace  called network:
```bash
kubectl create ns network
```

Create pod-a
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-a
  namespace: network
  labels:
    app: pod-a
spec:
  containers:
  - name: httpd
    image: httpd
    ports:
    - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: pod-a
  namespace: network
spec:
  selector:
    app: pod-a
  ports:
    - port: 80
      targetPort: 80
```
```bash
kubectl apply -f Pod-a.yaml
```
Create Pod-b
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-b
  namespace: network
  labels:
    app: pod-b
spec:
  containers:
  - name: pod-b
    image: curlimages/curl
    command: ["sleep", "3600"]
```
```bash
kubectl apply -f Pod-b.yaml
```
Create Pod-c
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-c
  namespace: network
  labels:
    app: pod-c
spec:
  containers:
  - name: pod-c
    image: curlimages/curl
    command: ["sleep", "3600"]
```
```bash 
kubectl apply -f pod-c.yaml
```
Create network plicy
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-only-pod-b
  namespace: network
spec:
  podSelector:
    matchLabels:
      app: pod-a
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: pod-b
```
```bash
kubectl apply -f policy.yaml
```
The above setup Demonstrate how to restrict pod-to-pod communication in Kubernetes using NetworkPolicy, allowing only specific pods (like pod-b) to access a target pod (pod-a) while blocking all others (like pod-c) within the same namespace.

From pod-b (should succeed):
```bash
kubectl exec -n network pod-b -- curl pod-a:80
```
Expected: You should see the HTML output from the Apache server running in pod-a.

 From pod-c (should fail)
 ```bash
 kubectl exec -n network pod-c -- curl pod-a:80
```
Expected: The request should fail (timeout or connection refused) because pod-c is not allowed by the NetworkPolicy.
![alt text](.\images\k8s-61.png)
![alt text](.\images\k8s-62.png)

**Service Accounts & Least Privilege**:

In Kubernetes (and EKS), Service Accounts (SAs) provide scoped identities for pods to interact with the Kubernetes API or external systems like AWS. The principle of least privilege means each pod should only get exactly the permissions it needs — nothing more.

What It Is (EKS Context)

**Service Account**: A Kubernetes object that pods can use to authenticate with the Kubernetes API

In EKS, this can be linked with IAM roles using IAM Roles for Service Accounts (IRSA).
This allows pods to access AWS services (like S3, DynamoDB) securely with fine-grained IAM policies.

**Example**:

list all S3 buckets from a pod using the AWS CLI.

Create an IAM Policy
```json
# s3-list-buckets-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    }
  ]
}
```
Command to Create the Policy
```bash
aws iam create-policy \
  --policy-name S3ListBucketsPolicy \
  --policy-document file://s3-list-buckets-policy.json
```
Create an OIDC provider for your EKS cluster (only once per cluster)
```bash
eksctl utils associate-iam-oidc-provider \
  --cluster <your-cluster-name> \
  --approve
```
Command to get the OIDC Provider URL:
```bash
aws eks describe-cluster \
  --name <your-cluster-name> \
  --query "cluster.identity.oidc.issuer" \
  --output text
```
Output will look like:
```bash
https://oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D3041E
```
Create an IAM Role with Trust Policy for the ServiceAccount
Replace <AWS_ACCOUNT_ID>, <OIDC_PROVIDER>, and <EKS_NAMESPACE>.
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/<OIDC_PROVIDER>"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "<OIDC_PROVIDER>:sub": "system:serviceaccount:<EKS_NAMESPACE>:s3-sa"
        }
      }
    }
  ]
}
```
Example with real values:
Assume:

AWS Account ID = 123456789012

OIDC Provider = oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D3041E

Namespace = default

The modified trust policy:
```json
#trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D3041E"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLED539D4633E53DE1B716D3041E:sub": "system:serviceaccount:default:s3-sa"
        }
      }
    }
  ]
}
```
```bash
aws iam create-role \
  --role-name EKSIRSAListS3Role \
  --assume-role-policy-document file://trust-policy.json
```
Attach the S3 list policy:
```bash
aws iam attach-role-policy \
  --role-name EKSIRSAListS3Role \
  --policy-arn arn:aws:iam::<AWS_ACCOUNT_ID>:policy/S3ListBucketsPolicy
````
Annotate IAM Role with OIDC and Create the Service Account
```bash
eksctl create iamserviceaccount \
  --name s3-sa \
  --namespace default \
  --cluster <your-cluster-name> \
  --attach-role-arn arn:aws:iam::<AWS_ACCOUNT_ID>:role/EKSIRSAListS3Role \
  --approve
```
 Deploy a Pod using that Service Account
 ```yaml
 # s3-bucket-lister.yaml
apiVersion: v1
kind: Pod
metadata:
  name: s3-bucket-lister
spec:
  serviceAccountName: s3-sa
  containers:
  - name: awscli
    image: amazonlinux:2
    command: ["/bin/sh", "-c", "yum install -y aws-cli && aws s3 ls && sleep 3600"]
```
```bash
kubectl apply -f s3-bucket-lister.yaml
```
Command to get a shell inside the pod:
```bash
kubectl exec -it s3-bucket-lister -- /bin/sh
```
Once you inside the pod run:
```bash
aws s3 ls
```
![alt text](.\images\k8s-63.png)
![alt text](.\images\k8s-64.png)
![alt text](.\images\k8s-65.png)
![alt text](.\images\k8s-66.png)


**Pod Security Standards (PSS)**
Pod Security Standards (PSS) are a set of predefined security policies recommended by Kubernetes to restrict what pods can do. These are grouped into 3 levels:

1.privileged – Least secure (allows everything)
Used in trusted environments. No restrictions — allows host access, privileged mode, root user, etc.

**Example**:
 Apply to namespace:

```bash
kubectl create ns ns-privileged
kubectl label ns ns-privileged \
  pod-security.kubernetes.io/enforce=privileged \
  pod-security.kubernetes.io/enforce-version=latest
```
Example Pod:
```yaml
# privileged-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: privileged-pod
  namespace: ns-privileged
spec::
  containers:
  - name: busybox
    image: busybox
    command: ["sleep", "3600"]
    securityContext:
      privileged: true
```
![alt text](.\images\k8s-67.png)

2.baseline – Medium restrictions (safe for most apps)
Description:

Disallows privileged containers.Allows running as root.Allows capabilities, hostNetwork, etc. in a limited way.
Apply to namespace:
```bash
kubectl create ns ns-baseline
kubectl label ns ns-baseline \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/enforce-version=latest
````
Example Pod:
```yaml
# baseline-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: baseline-pod
  namespace: ns-baseline
spec:
  containers:
  - name: nginx
    image: nginx
    securityContext:
      allowPrivilegeEscalation: false
```
Apply:
```bash
kubectl apply -f baseline-pod.yaml
```
Result: Allowed

Try violating with:
```yaml
# baseline-bad.yaml
apiVersion: v1
kind: Pod
metadata:
  name: bad-baseline
  namespace: ns-baseline
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sleep", "3600"]
    securityContext:
      privileged: true  
```
```bash
kubectl apply -f baseline-bad.yaml
```
Result: Rejected
![alt text](.\images\k8s-68.png)

3.restricted – Most secure (used in prod, multi-tenant)
Description:
Requires runAsNonRoot.Disallows hostNetwork, hostPID, privileged, etc.Disallows writing to root FS

Apply to namespace:
```bash
kubectl create ns ns-restricted
kubectl label ns ns-restricted \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest
```
Example Pod:
```yaml
# restricted-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: restricted-pod
  namespace: ns-restricted
spec:
  containers:
  - name: nginx
    image: nginx
    securityContext:
      runAsNonRoot: true
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
```
Apply:
```bash
kubectl apply -f restricted-pod.yaml
```
Result: Allowed

Try violating with:
```yaml
# restricted-bad.yaml
apiVersion: v1
kind: Pod
metadata:
  name: bad-restricted
  namespace: ns-restricted
spec:
  containers:
  - name: nginx
    image: nginx
    securityContext:
      runAsUser: 0  
```
```bash
kubectl apply -f restricted-bad.yaml
```
Result: Rejected
![alt text](.\images\k8s-69.png)

# Namespace
In Kubernetes, a namespace is a way to divide cluster resources between multiple users or teams. It's like a virtual cluster inside your Kubernetes cluster. Namespaces help you organize and isolate resources logically (like pods, services, deployments) for multi-tenant environments or for grouping components of applications.

Isolation: Separate environments (e.g., dev, staging, prod)

Access Control: Role-Based Access Control (RBAC) can be applied per namespace

Resource Quotas: Limit CPU/Memory usage per namespace

Name Collision Avoidance: Same name resources can exist in different namespaces

types of namespaces:

**default**:Used for user-created resources unless another namespace is specified

**kube-system**:Contains Kubernetes control plane components (e.g., kube-dns, kube-proxy)

**kube-public**:Publicly readable data (used rarely; accessible across all users)

**kube-node-lease**:Used for node heartbeats to improve performance of the node controller


Create namespace:
```bash
kubectl create namespace dev
```
List all namespaces
```bash
kubectl get namespaces
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  namespace: dev
spec:
  containers:
  - name: nginx
    image: nginx
```
Deploy to namespace
```bash
kubectl apply -f nginx-pod.yaml
```
Get pods in namespace
```bash
kubectl get pods -n dev
```
Delete namespace
```bash
kubectl delete namespace dev
```
![alt text](.\images\k8s-70.png)


#  Health Checks
**Liveness Probe**

Checks whether the container is still running. If this probe fails, Kubernetes will restart the container.

**Example**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-example
spec:
  containers:
  - name: myapp
    image: busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
```
 Test:
 ```bash
kubectl apply -f liveness-pod.yaml
kubectl describe pod liveness-example
kubectl get pod liveness-example -w
```
Creates a file /tmp/healthy.

Deletes it after 30 seconds.

cat /tmp/healthy will fail after that, triggering a restart.
![alt text](.\images\k8s-72.png)
![alt text](.\images\k8s-73.png)

**Readiness Probe**
Checks if the pod is ready to serve traffic. If it fails, the pod is removed from the Service Endpoints.

**Example**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-readiness
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80

```
Test:
```bash
kubectl apply -f readiness-pod.yaml
kubectl get endpoints nginx-service
kubectl describe pod readiness-example
```
If the probe is successful, you’ll see the pod’s IP under the endpoints.
![alt text](.\images\k8s-74.png)

**Startup Probe**
A Startup Probe is used to check whether your application within a container has started successfully.

If the startup probe fails, Kubernetes will restart the container. Until it passes, liveness and readiness probes are disabled.

**Example**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-startup
spec:
  containers:
  - name: nginx
    image: nginx
    command: ["/bin/sh", "-c", "sleep 20 && nginx -g 'daemon off;'"]
    ports:
    - containerPort: 80
    startupProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 5
      failureThreshold: 6

```
Apply the Pod:
```bash
kubectl apply -f nginx-startup.yaml
```
Watch the status:
```bash
kubectl get pods -w
```
Describe to verify probe result:
```bash
kubectl describe pod nginx-startup
```
![alt text](.\images\k8s-75.png)
![alt text](.\images\k8s-76.png)
 

# Monitoring

**Metric**:

A metric is a numeric measurement that represents the state, behavior, or performance of a system over time. In Kubernetes and monitoring, metrics are typically used to track resource usage, system performance, or application health in a time-series format.

**Types of Metrics**:

**Infrastructure metrics**:These include CPU, memory, disk, and network usage collected from Kubernetes nodes, used to monitor resource health and performance.

**Application metrics**:Custom metrics exposed by applications (e.g., via Prometheus client libraries) like request rate, error count, or business KPIs.

**Cluster-level metrics**:Metrics that give an overview of the Kubernetes cluster, such as number of pods, deployments, node status, and API server performance.

**Control plane metrics**:Metrics collected from Kubernetes components like kube-scheduler, controller-manager, and API server to monitor their health and activity.

**Kubelet cAdvisor metrics**:Metrics from the kubelet via cAdvisor, providing per-container stats like CPU, memory, filesystem, and network usage.

**Logging and Events**:Not metrics per se, but essential for debugging and auditing—logs capture container output, while events track cluster happenings (e.g., pod evictions or image pull errors).

# Prometheus
Prometheus is an open-source systems monitoring and alerting toolkit originally built at SoundCloud. It is widely used for monitoring containerized and Kubernetes-based environments.

It collects metrics from configured targets at regular intervals, stores them in a time-series database, and supports powerful querying using PromQL.

## Architecture
![alt text](.\images\k8s-77.png)
**Prometheus Server – The Core Brain**

The Prometheus server is the central part of the monitoring architecture. It performs four key functions:

1.Discovery of targets (like apps, nodes, or exporters) using service discovery mechanisms.

2.Retrieval of metrics from those targets via HTTP scraping.

3.Storage of metrics in its own efficient time-series database (TSDB).

4.Serving data via its HTTP API and Web UI so that it can be queried using PromQL or visualized with tools like Grafana.

The server constantly pulls data from its configured targets and appends it into the TSDB with timestamps, enabling historical and real-time analysis.

**HTTP Server – Interface, API, and Web UI**

The HTTP server built into Prometheus is what enables all user and tool interactions.

Key Features:

1.Web UI Interface
  
  Accessible on port 9090, the UI allows:
    
    1.Running PromQL queries
    2.Checking the status of scrape targets
    3.Viewing alerts
    4.Inspecting recording rules
Ideal for quick debugging, exploration, or learning.

2.RESTful API

Enables tools like Grafana, scripts, and monitoring integrations to query Prometheus.

Example usage:
```bash
curl "http://localhost:9090/api/v1/query?query=up"
```

3.Metric Endpoint

Prometheus exposes its own internal metrics at:
```bash
http://localhost:9090/metrics
```
This allows Prometheus to monitor itself.

4.Query Engine Access

Every dashboard or alert query hits this interface via PromQL.
This HTTP server is critical for both human users (via the browser) and systems (via APIs).

**Targets and Exporters – Metric Sources**

These are the applications, services, or system components that expose metrics Prometheus can scrape.

Instrumented Applications:

Applications that directly expose custom metrics using a Prometheus client library (e.g., in Go, Java, Python).

Example metrics exposed by a web app:
```pgsql
http_requests_total{method="GET"} 1234
response_time_seconds_bucket{le="0.1"} 50
```
**Exporters**:
Exporters act as bridges between Prometheus and third-party systems that don’t natively support Prometheus.
Common exporters:

node_exporter: System metrics (CPU, memory, disk)

blackbox_exporter: Probes endpoints (HTTP, ICMP)

jmx_exporter: JVM metrics

mysqld_exporter: MySQL metrics

Prometheus scrapes these targets at a configurable interval (e.g., every 15s).

**PushGateway – For Short-Lived or Batch Jobs**

In general, Prometheus pulls data, but batch jobs are often short-lived and may finish before Prometheus scrapes them.  

How PushGateway Helps:

These jobs push their metrics to the PushGateway.

Prometheus is then configured to scrape the PushGateway instead of the job itself.

This ensures metrics from short-lived tasks aren’t lost.

 Caution: PushGateway is not a long-term metrics store — you must explicitly delete old metrics or
 label them uniquely

Use cases:

Backup scripts

CI/CD jobs

ETL processes

**Service Discovery – Dynamic Target Detection**

Service discovery enables Prometheus to automatically find targets to scrape metrics from — instead of requiring users to manually configure IP addresses or hostnames.

This is especially important in cloud environments, Kubernetes clusters, or auto-scaling systems, where services, pods, or nodes come and go dynamically.

Prometheus supports multiple service discovery mechanisms, each tailored to specific platforms.

1.Kubernetes Service Discovery
This is one of the most powerful and widely used service discovery mechanisms in Prometheus.

**How it Works**:
Prometheus connects to the Kubernetes API server.

It continuously watches resources like:

Pods

Services

Nodes

Endpoints

Prometheus discovers these using label selectors and annotations.

**Example use cases**:
Scraping all pods with label app=web.

Scraping all node_exporters running as a DaemonSet.

Scraping only pods with annotation:
```yaml
prometheus.io/scrape: "true"
prometheus.io/port: "8080"
```

**Benefits**:

Automatically updates target list when pods are created or deleted.

Works with native Kubernetes constructs.

No need to hardcode anything.

Great for dynamic scaling environments.

**Example config**:

```yaml
scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

2.File-based Service Discovery (file_sd)

This method is used when you manually maintain a list of targets in a file, and Prometheus watches that file for changes.

**How it Works**:

You define a JSON or YAML file listing the targets.

Prometheus watches the file path for any changes.

When the file is updated (e.g., by a script or deployment tool), Prometheus reloads the targets.

**Use cases**:

Environments without built-in service discovery.

Static infrastructure or legacy systems.

Integration with configuration management tools like Ansible or Terraform.

Example JSON file (targets.json):

```json
[
  {
    "labels": {
      "job": "my_app"
    },
    "targets": ["10.0.0.1:9100", "10.0.0.2:9100"]
  }
]
```
Prometheus config:

```yaml
scrape_configs:
  - job_name: 'static_targets'
    file_sd_configs:
      - files:
        - /etc/prometheus/targets.json
```

3.Cloud Provider Service Discovery

Prometheus can integrate directly with major cloud platforms to automatically discover infrastructure components like VMs or services.

Supported Providers:
Amazon EC2 (AWS)

Google Cloud Engine (GCE)

Azure

Example – EC2 Discovery:
Prometheus can discover EC2 instances in a specific region with matching tags or security groups.

Useful for scraping node_exporter running on EC2 instances.

Prometheus config for EC2:
```yaml
scrape_configs:
  - job_name: 'ec2-instances'
    ec2_sd_configs:
      - region: ap-south-1
        access_key: YOUR_ACCESS_KEY
        secret_key: YOUR_SECRET_KEY
```
**Benefits**:

Dynamically tracks new/removed cloud instances.

Perfect for monitoring VM-based infrastructure in the cloud.

4.DNS-based Discovery
DNS-based service discovery is a lightweight and simple method where Prometheus resolves DNS records periodically.

**How it Works**:

You provide DNS names (A/AAAA/SRV records) instead of IPs.

Prometheus resolves the DNS and uses the IPs as targets.

It refreshes this resolution periodically.

**Use cases**:
Environments using DNS-based service registration

Integrations with tools like Consul or CoreDNS

Legacy applications that register via DNS

**Example**:
```yaml
scrape_configs:
  - job_name: 'dns-service'
    static_configs:
      - targets: ['service-name.my-dns.local:9100']
```
**Benefits**:

Very easy to set up.

No dependency on cloud or Kubernetes APIs.

Good for simple deployments or legacy systems.

5.Consul Service Discovery
Consul is a popular service discovery and service mesh tool.

**How it Works**:

Prometheus queries the Consul catalog to get a list of services and nodes.

Targets are discovered dynamically as services register or deregister in Consul.

**Example use case**:
Discovering a set of backend microservices registered in Consul.

Prometheus config:
```yaml
scrape_configs:
  - job_name: 'consul_services'
    consul_sd_configs:
      - server: 'localhost:8500'
```
**Benefits**:

Integrates well with HashiCorp stack (Consul, Nomad, Vault).

Automatic updates as services come online or go offline.

**PromQL – Prometheus Query Language**

PromQL is a domain-specific language used to query and analyze time-series data.

Capabilities:

Filter data using labels

Perform math operations

Calculate rates, averages, percentiles

Aggregate across dimensions (e.g., by pod, namespace, app)

**Examples**:

Rate of HTTP requests:

```scss
rate(http_requests_total[5m])
```
Average CPU usage by pod:
```scss
avg(rate(container_cpu_usage_seconds_total[1m])) by (pod)
```
**PromQL is used for**:

Dashboards

Alerts

Historical data analysis

Web UI queries

**Alertmanager – Intelligent Alert Routing**

Prometheus generates alerts based on defined rules, but it delegates alert notification and delivery to Alertmanager.

**Features**:
Grouping: Merges related alerts into a single notification.

Deduplication: Prevents alert spamming.

Routing: Sends different alerts to different teams (e.g., dev, ops).

Silencing: Temporarily suppress alerts during maintenance.

**Integrations**:
Email

Slack

Microsoft Teams

Webhooks

PagerDuty, Opsgenie

Prometheus and Alertmanager are typically deployed together, but they run as separate services.

**TSDB – Time Series Database (Internal)**

Prometheus uses a custom-built Time Series Database to store metrics.

Structure:
  Stores metrics as:
  ```php-template
  <metric_name>{labels} => value @ timestamp
  ```

Each combination of metric name + labels creates a time series.

Automatically compresses and stores the data efficiently.

Features:

High ingestion rate (millions of samples/sec)

Supports retention (e.g., delete after 15 or 30 days)

In-memory index for performance

WAL (Write-Ahead Log) for crash recovery

**Grafana – Dashboards for Humans**

While Prometheus Web UI is basic, Grafana is the de facto tool for real-time, interactive dashboards.

Features:
Connects to Prometheus via HTTP API

**Visualizes metrics using**:

Graphs

Gauges

Tables

Heatmaps

**Supports**:

Dashboard sharing

Role-based access

Template variables

Thresholds and annotations

Grafana allows teams to monitor business KPIs, infrastructure metrics, and app health at a glance.

## Full Flow of How Prometheus Works:

1.Applications and Exporters expose metrics at /metrics

2.Service Discovery dynamically detects and updates targets

3.Prometheus Server scrapes metrics on schedule

4.PushGateway is used by short-lived jobs to deliver metrics

5.Data is stored efficiently in the internal TSDB

6.Prometheus evaluates alerting rules

7.Alerts are sent to Alertmanager for routing and delivery

8.Metrics are queried using PromQL via Web UI, API, or Grafana

9.Grafana visualizes the metrics in dashboards

10.DevOps teams monitor, debug, and respond in real time


## Installing Prometheus

We need to add the Helm Stable Charts for your local client. Execute the below command:
```bash
helm repo add stable https://charts.helm.sh/stable
```
Add Prometheus Helm repo
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```
Create Prometheus namespace
```bash
kubectl create namespace prometheus
```
Install Prometheus
```bash
helm install stable prometheus-community/kube-prometheus-stack -n prometheus
```
![alt text](.\images\k8s-78.png)
To check whether Prometheus is installed or not use the below command
```bash
kubectl get pods -n prometheus
```
To check the services file (svc) of the Prometheus
```bash
kubectl get svc -n prometheus
```
![alt text](.\images\k8s-79.png)
Grafana will be coming along with Prometheus as the stable version.This output is conformation that our Prometheus is installed successfully there is no need of installing Grafana as a separate tool it comes along with Prometheus

expose Prometheus and Grafan to the external world

there are 2 ways to expose

1. through Node Port

2. through LoadBalancer

go with the LoadBalancer to attach the load balancer we need to change from ClusterIP to LoadBalancer

command to get the svc file

```bash
kubectl edit svc stable-kube-prometheus-sta-prometheus -n prometheus
```
change it from Cluster IP to LoadBalancer after changing make sure you save the file

![alt text](.\images\k8s-80.png)
```bash
kubectl get svc -n prometheus
```
![alt text](.\images\k8s-81.png)

To Access the Premetheus web UI open any browser and search the below url
```bash
http://<EXTERNAL-IP>:9090
```
![alt text](.\images\k8s-82.png)
To verify if Prometheus is monitoring your Kubernetes cluster, you can use the Prometheus UI effectively by checking for these key indicators:

click on Status → Targets in the UI.
Look for Targets like kubelet, node-exporter, kube-state-metrics, or your app exporters

**Example entries**:

kubernetes-service-endpoints

kubelet

prometheus-kube-state-metrics

prometheus-node-exporter

**Graph Tab**

The Graph tab in Prometheus is used to visually see how your metrics change over time. You type a query using PromQL (Prometheus Query Language) in the input box, and when you click "Execute", it shows a line graph based on the results of that query. This is useful when you want to understand trends, patterns, or spikes in your metrics — like how CPU usage or HTTP request rates have been changing over the last hour or day.

***Example**
1.Go to the Graph tab in Prometheus UI.

2.In the query box, type:

CPU Usage (per Node)
```promql
rate(node_cpu_seconds_total{mode!="idle"}[5m])
```

3.Click on the "Execute" button

4.You will see a list of results under the query box — these are time series.

5.Now click on the "Graph" button (next to "Table") — it will plot these time series on a chart.
![alt text](.\images\k8s-83.png)

CPU Usage % (per Node)
```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```
![alt text](.\images\k8s-84.png)

**Table Tab**

The Table tab is used when you want to see the raw, actual values of your metrics instead of a graph. After you run a PromQL query, the table will show a list of results — each row contains the metric name, its labels (like pod name, job, or instance), the latest value, and a timestamp.

**Example**
1.Go to the same query box.

2.Type this query:
```promql
up
```
3.Click "Execute".

4.Now click on the "Table" button to switch views (below the query box).

5.You’ll see a table with columns like:
   
  Metric Name: up{instance="...", job="..."}

  Value: 1 means up, 0 means down

  Timestamp: the time of the last scrape
![alt text](.\images\k8s-85.png)

Let us deploy an application along with a metrics exporter and verify whether Prometheus is successfully scraping the metrics.

**ServiceMonitor**

A ServiceMonitor is like a guide that tells Prometheus which services to collect metrics from inside your Kubernetes cluster.

When you deploy an application that gives out metrics (like using a /metrics endpoint), Prometheus won’t automatically know about it. That’s where a ServiceMonitor helps.

It gives Prometheus the following details:

1.What the name/labels of the service are

2.Which port and path to look for metrics (like /metrics)

3.How often it should check (like every 15 seconds)

**How it Works**:

Your app has a Kubernetes Service (e.g., myapp-service) and it exposes a /metrics endpoint.

You write a ServiceMonitor that tells Prometheus:

1."Look for services with label app: myapp"

2."Scrape from the metrics port"

3.Prometheus Operator sees this ServiceMonitor and automatically adds that service to Prometheus.

**Example**

```yaml
#nginx.conf
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
data:
  nginx.conf: |
    worker_processes  1;

    events {
      worker_connections  1024;
    }

    http {
      server {
        listen 80;

        location /stub_status {
          stub_status;
          allow 127.0.0.1;
          deny all;
        }

        location / {
          return 200 'OK';
        }
      }
    }
```
This nginx.conf stored in the ConfigMap is a custom configuration for the NGINX web server. It sets up a simple HTTP server that listens on port 80 and enables a special endpoint called /stub_status. 

This endpoint shows basic internal metrics about NGINX, like the number of active connections and request counts. However, it’s secured so only requests from within the pod (localhost) can access it — external requests are blocked.

The purpose of this setup is to allow the NGINX Prometheus exporter (running in the same pod) to safely collect metrics from /stub_status. To make NGINX use this config, the file is mounted into the container at /etc/nginx/nginx.conf, replacing the default configuration. This ensures that the NGINX server starts with the correct settings for metric exporting.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
          volumeMounts:
            - name: nginx-config
              mountPath: /etc/nginx/nginx.conf
              subPath: nginx.conf
        - name: nginx-exporter
          image: nginx/nginx-prometheus-exporter:1.1.0
          args:
            - "-nginx.scrape-uri=http://127.0.0.1:80/stub_status"
          ports:
            - containerPort: 9113
      volumes:
        - name: nginx-config
          configMap:
            name: nginx-config
```
Deployment runs two containers in one pod:

nginx: A web server using a custom config file (nginx.conf) from a ConfigMap, mounted at /etc/nginx/nginx.conf. It enables /stub_status for metrics.

nginx-exporter: A Prometheus exporter that reads NGINX metrics from http://127.0.0.1:80/stub_status and exposes them on port 9113.

The ConfigMap is mounted as a volume so NGINX uses the right configuration.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  selector:
    app: nginx
  ports:
    - name: http
      port: 80
      targetPort: 80
    - name: metrics
      port: 9113
      targetPort: 9113
  type: LoadBalancer
```
This Service exposes the NGINX application and its metrics to external users and monitoring tools. It selects the NGINX pod using the label app: nginx and maps two ports: port 80 for regular HTTP traffic and port 9113 for Prometheus to scrape metrics from the NGINX exporter.

 By using the LoadBalancer type, the service gets a public IP (in supported environments), allowing external access to both the web server and the metrics endpoint.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nginx-servicemonitor
  labels:
    release: stable  # Must match Prometheus's release label
spec:
  selector:
    matchLabels:
      app: nginx
  endpoints:
    - port: metrics
      interval: 15s
  namespaceSelector:
    matchNames:
      - default
```
This ServiceMonitor tells Prometheus to scrape metrics from the NGINX service. It looks for services with the label app: nginx in the default namespace. 

It targets the metrics port (9113) every 15 seconds. The release: stable label is important—it must match the label used by your Prometheus instance so that the Prometheus Operator can detect and apply this configuration. 

This setup ensures that Prometheus automatically collects metrics from the NGINX exporter without manual scrape configuration.
![alt text](.\images\k8s-86.png)

Check Targets Being Scraped

In the UI, go to:

Status → Targets

You’ll see a list of endpoints Prometheus is trying to scrape.

Look for your service (e.g., nginx).

The status should show "UP" if it’s working.
![alt text](.\images\k8s-87.png)

Run a PromQL Query

In the “Expression” input box (top of the UI), try a test query like:

Check if the NGINX exporter is working:
```promql
up{job="nginx"}
```
![alt text](.\images\k8s-88.png)

View active connections from NGINX:
```promql
nginx_connections_active
```
![alt text](.\images\k8s-89.png)

Exporter Metrics (Meta)

Exporter uptime (in seconds):

```promql
nginx_exporter_build_info
```
Shows version info and confirms the exporter is loaded.
![alt text](.\images\k8s-90.png)

To see the metrics

open this in your browser:
```bash
http://<EXTERNAL-IP>:9090/metrics
```
![alt text](.\images\k8s-91.png)

Alert Rule Example: NGINX Down

Create a YAML file like this (e.g., nginx-alert.yaml):

```yaml

apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: immediate-test-alert
  namespace: prometheus
  labels:
    release: stable
spec:
  groups:
    - name: immediate-test-alerts
      rules:
        - alert: ImmediateTestAlert
          expr: vector(1)  # This expression always evaluates to 1, triggering the alert immediately
          for: 0s          # No wait time; alert triggers immediately
          labels:
            severity: critical
          annotations:
            summary: "Immediate Test Alert"
            description: "This is a test alert that fires immediately."
      
```
This PrometheusRule defines a test alert that is designed to fire immediately — it helps you verify that Prometheus is correctly loading alert rules and displaying them in the Alerts UI.

Apply the alert rule:
```bash
kubectl apply -f nginx-alert-rule.yaml
```
Check it's created:
```bash
kubectl get prometheusrule -n <your-prometheus-namespace>
```
Go to the “Alerts” tab:

At the top menu bar, click on “Alerts”.

You’ll see a list of active, pending, or inactive alerts.

You should see your test alert:
```makefile
ImmediateTestAlert
State: Firing
```
![alt text](.\images\k8s-92.png)

**Example**:

PrometheusRule: Pod Restart Alert
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: pod-restart-alert
  namespace: prometheus
  labels:
    release: prometheus
spec:
  groups:
    - name: pod-health-alerts
      rules:
        - alert: PodRestartingFrequently
          expr: increase(kube_pod_container_status_restarts_total[5m]) > 3
          for: 1m
          labels:
            severity: warning
          annotations:
            summary: "Pod restarting frequently"
            description: "Pod {{ $labels.pod }} in namespace {{ $labels.namespace }} has restarted more than 3 times in the last 5 minutes."
```
This alert triggers if any pod restarts more than 3 times in the last 5 minutes, which could indicate a crash loop or instability.


create a pod with a crash loop to test it:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crashloop
  labels:
    app: test
spec:
  restartPolicy: Always
  containers:
    - name: fail
      image: busybox
      command: ["sh", "-c", "exit 1"]

```

```bash
kubectl apply -f pod-restart-alert.yaml
```
![alt text](.\images\k8s-93.png)
![alt text](.\images\k8s-94.png)



##  What is Grafana?

**Grafana** is an open-source data visualization and analytics platform. It allows users to query, visualize, alert on, and explore metrics, logs, and traces from multiple data sources.

Grafana is commonly used with Prometheus, Loki, InfluxDB, Elasticsearch, and others in cloud-native environments.

###  Key Features
- Combine data from multiple sources (metrics, logs, traces)
- Create rich dashboards with graphs, charts, tables, heatmaps, etc.
- Set up alerting rules and notifications
- Share dashboards with teams
- Secure access with authentication and RBAC
- Extend using plugins

---

##  Grafana Architecture (Component-Wise Breakdown)
![alt text](.\images\k8s-114.png)

###  1. Frontend (User Interface)
- Built using **React** and **TypeScript**
- Dashboards, alerts, and user interactions are rendered in the browser
- Communicates with the backend via REST APIs

###  2. Backend (Core Logic & API Layer)
- Handles Grafana's core services and logic:
  - **REST APIs**
  - **Dashboard engine**
  - **Alerting engine**
  - **Authentication and access control**
  - **Plugin system**
- Evaluates alert rules and communicates with data sources

###  3. Data Source Layer
Grafana supports integration with various data sources:
- **Metrics**: Prometheus, CloudWatch, Graphite, InfluxDB
- **Logs**: Loki, Elasticsearch
- **Traces**: Tempo, Jaeger
- **Databases**: MySQL, PostgreSQL

###  4. Storage Layer (Metadata DB)
Stores Grafana's internal metadata:
- SQLite (default), PostgreSQL, or MySQL
- Contains:
  - Dashboard configurations
  - Alert rules
  - User sessions and organizations
  - API keys and preferences

---

##  Grafana Alerting Flow

1. Alert rules are defined via the Grafana UI or API.
2. The **Alert Rule Evaluation Engine** queries data sources at specified intervals.
3. Alerts are evaluated as either **Firing** or **Resolved**.
4. Notifications are sent to:
   - **Slack**
   - **PagerDuty**
   - **Grafana OnCall**
   - or forwarded to **Prometheus Alertmanager** (if configured)





**Exposing Grafana UI:**

we will get grafana while installing prometheus with above commands used for prometheus 

Get the service:
```bash
kubectl get svc -n prometheus
```
![alt text](.\images\k8s-95.png)

command to edit the SVC file of grafana

```bash
kubectl edit svc stable-grafana -n prometheus
```
![alt text](.\images\k8s-96.png)
![alt text](.\images\k8s-97.png)
To Access the Premetheus web UI open any browser and search the below url
```bash
http://<EXTERNAL-IP>
```
![alt text](.\images\k8s-98.png)

```bash
kubectl get secret --namespace prometheus stable-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```
use the above command to get the password
the user name is admin
![alt text](.\images\k8s-99.png)

By Default Prometheus is added as data source if not we have to manually add it.

Use the search bar to type "data source", then select "Data sources" from the results to navigate to the configuration page where you can add Prometheus 
![alt text](.\images\k8s-100.png)

By default, Prometheus is already configured as a data source in Grafana.
![alt text](.\images\k8s-101.png)

Steps to Build or Import Dashboards

In Grafana, click the "+" (Create) icon → "Import".
![alt text](.\images\k8s-102.png)

Use these popular dashboard IDs from Grafana.com:

315 – Kubernetes Cluster Monitoring (via kube-state-metrics)

8588 – Node Exporter Full

15757 – kube-prometheus-stack full overview

Enter the ID, click Load
![alt text](.\images\k8s-103.png)
select your Prometheus data source, then click Import.
![alt text](.\images\k8s-104.png)
![alt text](.\images\k8s-105.png)

Application Dashboard:
NGINX Prometheus Exporter-12708
![alt text](.\images\k8s-106.png)


**Custom Dashboards**

Click on '+' and click on 'New dashboard'
![alt text](.\images\k8s-107.png)

Click on Addvisualization
![alt text](.\images\k8s-108.png)

Select the Pometheus Data source
![alt text](.\images\k8s-109.png)

In Grafana, navigate to the Queries tab to enter PromQL manually using the Code option. Type your query in the input box and click Run queries to visualize metrics from Prometheus.
![alt text](.\images\k8s-110.png)

```promql
rate(node_cpu_seconds_total{mode!="idle"}[5m])
```
Shows CPU usage across all modes except idle.
![alt text](.\images\k8s-111.png)

```promql
node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes
```
Total used memory on each node.
![alt text](.\images\k8s-112.png)

```promql
100 - (node_filesystem_free_bytes{mountpoint="/"} * 100 / node_filesystem_size_bytes{mountpoint="/"})
```
 Node Disk Usage %
![alt text](.\images\k8s-113.png)


Alerting-rules:

To create a new alert rule in Grafana, click the "+" (plus) icon in the top menu.
From the dropdown, select "New alert rule" to begin configuring your alert.
![alt text](.\images\k8s-115.png)

In the alert rule creation screen, first enter a name for your alert rule in the "Name" field.
Then, define a PromQL query in the provided input box to specify the alert condition logic.
![alt text](.\images\k8s-116.png)

In Step 3, choose a folder to organize your alert rule, or click “+ New folder” to create one.
![alt text](.\images\k8s-117.png)

Enter the Folder name and click on create.
![alt text](.\images\k8s-118.png)

In Step 4, set the evaluation behavior by selecting or creating a new evaluation group to define when the alert is checked.
Set a pending period (e.g., 1m) to require the alert condition to remain true for that duration before triggering.
![alt text](.\images\k8s-119.png)

Enter a name like "Testing-alerts" and set an interval like "10s" to define how frequently the rule is evaluated.
Click "Create" to finalize the new evaluation group for your alert rule.
![alt text](.\images\k8s-120.png)

Set Pending period to delay alert firing until the condition holds (e.g., 10s), or choose None for immediate triggering.
Keep firing for defines how long the alert stays active after recovery—None means it stops immediately.
![alt text](.\images\k8s-121.png)


Choose the contact point as shon below and click on Saverule and exit.
![alt text](.\images\k8s-123.png)

From the Alert rules tab, you can see alerts grouped under folders like Test-alerts and Testing-alerts, with active alerts showing as Firing.
You can view or edit each alert directly from this screen for quick management.
![alt text](.\images\k8s-124.png)

Let’s say you want to alert if nginx-5889c9fbb8-n7qq5 is deleted:
```promql
absent(kube_pod_status_ready{condition="true", pod="nginx-5889c9fbb8-n7qq5", namespace="default"})
```
This will trigger immediately when that specific pod is gone or not ready.
```promql
avg(rate(container_cpu_usage_seconds_total[5m])) * 100 > 0.15
```
If your CPU usage is already above 0.15, it should show as FIRING in a few seconds to 1 minute.


Force a trigger

```bash
kubectl exec -it <pod-name> -- sh
yes > /dev/null
```
(this creates high CPU load)

