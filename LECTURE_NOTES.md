# Kubernetes YAML Configuration - Lecture Notes

## Table of Contents
1. [YAML Fundamentals](#yaml-fundamentals)
2. [Kubernetes Pods](#kubernetes-pods)
3. [Replication Controllers](#replication-controllers)
4. [ReplicaSets](#replicasets)
5. [Deployments](#deployments)
6. [Best Practices](#best-practices)

---

## YAML Fundamentals

### What is YAML?
YAML (YAML Ain't Markup Language) is a human-readable data serialization language commonly used for configuration files. It's the primary format for defining Kubernetes resources.

### Basic YAML Syntax

#### 1. Key-Value Pairs
Simple mappings of keys to values:
```yaml
Fruit: Apple
Vegetable: Carrot
Grain: Rice
```

#### 2. Arrays/Lists
Two ways to define lists:
```yaml
# Inline format
Fruits:
-   Apple
-   Banana
-   Orange

# Block format
Vegetables:
  - Carrot
  - Broccoli
  - Spinach
```

#### 3. Dictionaries/Objects
Nested key-value structures:
```yaml
Banana:
  Color: Yellow
  Taste: Sweet
  Origin: Ecuador
```

#### 4. Nested Structures
Complex hierarchical data:
```yaml
Fruits:
  -   Apple:
        Color: Red
        Taste: Sweet
        Origin: USA
  -   Banana:
        Color: Yellow
        Taste: Sweet
        Origin: Ecuador
```

### YAML Rules
- **Indentation matters**: Use 2 or 4 spaces consistently (never tabs)
- **Case sensitive**: `name` ≠ `Name`
- **Comments**: Start with `#`
- **Strings**: Can be unquoted unless containing special characters

---

## Kubernetes Pods

### What is a Pod?
A Pod is the smallest deployable unit in Kubernetes. It represents a single instance of a running process in your cluster and can contain one or more containers.

### Basic Pod Definition

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: myapp
    Type: frontend

spec:
  containers:
    - name: my-container
      image: nginx
```

### Pod Components Explained

#### 1. **apiVersion**
- Specifies the Kubernetes API version
- For Pods: `v1`
- Different resources use different API versions

#### 2. **kind**
- Defines the type of Kubernetes object
- Options: Pod, Deployment, Service, ReplicaSet, etc.

#### 3. **metadata**
- Contains identifying information:
  - **name**: Unique identifier for the Pod
  - **labels**: Key-value pairs for organizing and selecting resources

#### 4. **spec**
- Describes the desired state:
  - **containers**: List of containers to run in the Pod
    - **name**: Container name
    - **image**: Docker image to use

### When to Use Pods Directly
- Quick testing and debugging
- One-off tasks or jobs
- Learning Kubernetes basics

**Note**: In production, use higher-level controllers (Deployments, ReplicaSets) instead of creating Pods directly.

---

## Replication Controllers

### What is a Replication Controller?
A Replication Controller ensures that a specified number of Pod replicas are running at all times. If a Pod fails, the controller automatically creates a new one.

### Replication Controller Definition

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: my-replication-controller
  labels:
    app: myapp
    Type: frontend

spec:
  replicas: 3
  selector:
    app: myapp
    Type: frontend
  template:
    metadata:
      labels:
        app: myapp
        Type: frontend
    spec:
      containers:
        - name: my-container
          image: nginx        
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "64Mi"
              cpu: "250m"
            limits:
              memory: "128Mi"
              cpu: "500m"
```

### Key Components

#### 1. **replicas**
- Number of Pod copies to maintain
- Controller ensures this number is always running

#### 2. **selector**
- Labels used to identify which Pods belong to this controller
- Must match the labels in the Pod template

#### 3. **template**
- Pod template used to create new Pods
- Contains the same structure as a standalone Pod definition

#### 4. **resources**
- **requests**: Minimum resources guaranteed to the container
- **limits**: Maximum resources the container can use

### Limitations
- Uses equality-based selectors only
- Being phased out in favor of ReplicaSets
- Maintained for backward compatibility

---

## ReplicaSets

### What is a ReplicaSet?
ReplicaSet is the next-generation Replication Controller with more sophisticated selector support. It's the recommended way to ensure Pod replication.

### ReplicaSet Definition

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-replica-set    
  labels:
    app: myapp
    Type: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      Type: frontend
  template:
    metadata:
      labels:
        app: myapp
        Type: frontend
    spec:
      containers:
        - name: my-container
          image: nginx
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "64Mi"
              cpu: "250m"
            limits:
              memory: "128Mi"
              cpu: "500m"
```

### Differences from Replication Controller

| Feature | Replication Controller | ReplicaSet |
|---------|----------------------|------------|
| API Version | `v1` | `apps/v1` |
| Selector Type | Equality-based | Set-based |
| Selector Key | `selector` | `selector.matchLabels` |
| Recommended | No | Yes (via Deployments) |

### Selector Types

#### Equality-based (Replication Controller)
```yaml
selector:
  app: myapp
  Type: frontend
```

#### Set-based (ReplicaSet)
```yaml
selector:
  matchLabels:
    app: myapp
    Type: frontend
  matchExpressions:
    - key: environment
      operator: In
      values:
        - prod
        - staging
```

---

## Deployments

### What is a Deployment?
A Deployment provides declarative updates for Pods and ReplicaSets. It's the highest-level abstraction for managing stateless applications in Kubernetes.

### Deployment Definition

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment    
  labels:
    app: myapp
    Type: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      Type: frontend
  template:
    metadata:
      labels:
        app: myapp
        Type: frontend
    spec:
      containers:
        - name: my-container
          image: nginx
          ports:
            - containerPort: 80
          resources:
            requests:
              memory: "64Mi"
              cpu: "250m"
            limits:
              memory: "128Mi"
              cpu: "500m"
```

### Why Use Deployments?

#### 1. **Rolling Updates**
- Update applications without downtime
- Gradually replace old Pods with new ones

#### 2. **Rollback Capability**
- Revert to previous versions if issues occur
- Maintains revision history

#### 3. **Scaling**
- Easily scale up or down
- `kubectl scale deployment my-deployment --replicas=5`

#### 4. **Self-Healing**
- Automatically replaces failed Pods
- Ensures desired state is maintained

#### 5. **Declarative Updates**
- Update by modifying the YAML and reapplying
- Kubernetes handles the transition

### Deployment Strategies

#### Rolling Update (Default)
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

#### Recreate
```yaml
spec:
  strategy:
    type: Recreate
```

---

## Resource Management

### Understanding Resource Requests and Limits

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "250m"
  limits:
    memory: "128Mi"
    cpu: "500m"
```

#### **Requests**
- Minimum guaranteed resources
- Used by scheduler to place Pods on nodes
- Container gets at least this amount

#### **Limits**
- Maximum resources allowed
- Container cannot exceed these values
- Prevents resource exhaustion

#### **CPU Units**
- `1` = 1 CPU core
- `250m` = 0.25 cores (millicores)
- `1000m` = 1 core

#### **Memory Units**
- `Mi` = Mebibyte (1024² bytes)
- `Gi` = Gibibyte (1024³ bytes)
- `64Mi` = 67,108,864 bytes

---

## Best Practices

### 1. **Use Labels Effectively**
```yaml
labels:
  app: myapp
  environment: production
  version: v1.0
  tier: frontend
```

### 2. **Always Set Resource Requests and Limits**
- Prevents resource starvation
- Enables efficient scheduling
- Improves cluster stability

### 3. **Use Deployments, Not Pods Directly**
- Enables rolling updates
- Provides rollback capability
- Automatic Pod replacement

### 4. **Prefer ReplicaSets Over Replication Controllers**
- More flexible selectors
- Better supported
- Future-proof

### 5. **Use Namespace for Organization**
```yaml
metadata:
  name: my-deployment
  namespace: production
```

### 6. **Version Control Your YAML Files**
- Track changes over time
- Enable collaboration
- Simplify rollbacks

### 7. **Use Meaningful Names**
- Descriptive resource names
- Consistent naming conventions
- Include environment indicators

### 8. **Document Your Configurations**
```yaml
# Production frontend deployment
# Handles web traffic for main application
kind: Deployment
metadata:
  name: frontend-prod
```

---

## Common kubectl Commands

### Working with Pods
```bash
# Create a Pod
kubectl apply -f pods/createpod.yml

# List all Pods
kubectl get pods

# Describe a Pod
kubectl describe pod my-pod

# Delete a Pod
kubectl delete pod my-pod

# View Pod logs
kubectl logs my-pod
```

### Working with ReplicaSets
```bash
# Create a ReplicaSet
kubectl apply -f replicaset/replicaset.yaml

# List ReplicaSets
kubectl get replicaset

# Scale a ReplicaSet
kubectl scale replicaset my-replica-set --replicas=5

# Delete a ReplicaSet
kubectl delete replicaset my-replica-set
```

### Working with Deployments
```bash
# Create a Deployment
kubectl apply -f deployment/app-deploy.yaml

# List Deployments
kubectl get deployments

# Update a Deployment
kubectl apply -f deployment/app-deploy.yaml

# Scale a Deployment
kubectl scale deployment my-deployment --replicas=5

# View rollout status
kubectl rollout status deployment my-deployment

# View rollout history
kubectl rollout history deployment my-deployment

# Rollback to previous version
kubectl rollout undo deployment my-deployment

# Rollback to specific revision
kubectl rollout undo deployment my-deployment --to-revision=2
```

---

## Comparison Table

| Feature | Pod | ReplicationController | ReplicaSet | Deployment |
|---------|-----|----------------------|------------|------------|
| Auto-healing | ❌ | ✅ | ✅ | ✅ |
| Scaling | ❌ | ✅ | ✅ | ✅ |
| Rolling Updates | ❌ | ❌ | ❌ | ✅ |
| Rollback | ❌ | ❌ | ❌ | ✅ |
| Set-based Selectors | N/A | ❌ | ✅ | ✅ |
| Recommended for Production | ❌ | ❌ | ⚠️ | ✅ |
| Direct Use | Testing | Legacy | Rare | Yes |

---

## Summary

### Key Takeaways

1. **YAML** is the configuration language for Kubernetes
   - Human-readable and easy to version control
   - Indentation and structure are critical

2. **Pods** are the smallest deployable units
   - Usually managed by controllers, not created directly
   - Can contain one or more containers

3. **Replication Controllers** ensure Pod availability
   - Legacy but still functional
   - Being replaced by ReplicaSets

4. **ReplicaSets** provide advanced Pod management
   - Support set-based label selectors
   - Usually managed by Deployments

5. **Deployments** are the recommended abstraction
   - Support rolling updates and rollbacks
   - Declarative state management
   - Production-ready

6. **Resource management** is essential
   - Set requests for scheduling
   - Set limits to prevent overconsumption
   - Improves cluster stability

### Learning Path

1. Start with YAML basics
2. Create simple Pods
3. Understand ReplicaSets
4. Master Deployments
5. Learn resource management
6. Practice with kubectl commands
7. Implement in production

---

## Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [YAML Syntax Guide](https://yaml.org/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- Practice cluster: [Minikube](https://minikube.sigs.k8s.io/)

---

**Last Updated**: December 29, 2025
