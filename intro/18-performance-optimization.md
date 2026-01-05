# Performance Optimization

## 🎯 Learning Objectives

By the end of this module, you will:

- Master advanced performance tuning techniques for Kubernetes clusters
- Implement comprehensive resource optimization strategies
- Configure advanced scheduling and resource allocation policies
- Optimize application performance through container and JVM tuning
- Design high-performance networking and storage solutions
- Implement advanced caching and CDN strategies
- Master performance testing and load testing methodologies
- Configure advanced monitoring and profiling tools
- Optimize database performance in Kubernetes environments
- Implement advanced autoscaling and resource management patterns

## ⚡ Cluster-Level Performance Optimization

### Advanced Node Optimization

```yaml
# high-performance-nodes.yaml
apiVersion: v1
kind: Node
metadata:
  name: high-perf-node-001
  labels:
    node-type: "high-performance"
    cpu-optimized: "true"
    network-optimized: "true"
    storage-optimized: "true"
  annotations:
    performance.kubernetes.io/cpu-governor: "performance"
    performance.kubernetes.io/numa-topology: "enabled"
    performance.kubernetes.io/hugepages: "enabled"
    performance.kubernetes.io/isolation: "strict"
spec:
  # Node configuration for maximum performance
  capacity:
    cpu: "32"
    memory: "128Gi"
    hugepages-1Gi: "64Gi"
    hugepages-2Mi: "2Gi"
    nvidia.com/gpu: "4"

---
# DaemonSet for node performance tuning
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-performance-tuner
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: node-performance-tuner
  template:
    metadata:
      labels:
        app: node-performance-tuner
    spec:
      hostNetwork: true
      hostPID: true
      hostIPC: true
      tolerations:
      - operator: Exists
      containers:
      - name: tuner
        image: custom/node-performance-tuner:v1.0.0
        securityContext:
          privileged: true
        command:
        - /bin/bash
        - -c
        - |
          #!/bin/bash
          set -e
          
          echo "Applying performance optimizations..."
          
          # CPU Performance Governor
          echo performance > /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
          
          # Disable CPU idle states for low latency
          for cpu in /sys/devices/system/cpu/cpu*/cpuidle/state*/disable; do
            echo 1 > $cpu 2>/dev/null || true
          done
          
          # Network optimizations
          echo 'net.core.rmem_max = 134217728' >> /etc/sysctl.conf
          echo 'net.core.wmem_max = 134217728' >> /etc/sysctl.conf
          echo 'net.ipv4.tcp_rmem = 4096 87380 134217728' >> /etc/sysctl.conf
          echo 'net.ipv4.tcp_wmem = 4096 65536 134217728' >> /etc/sysctl.conf
          echo 'net.core.netdev_max_backlog = 5000' >> /etc/sysctl.conf
          echo 'net.ipv4.tcp_congestion_control = bbr' >> /etc/sysctl.conf
          
          # Memory optimizations
          echo 'vm.swappiness = 1' >> /etc/sysctl.conf
          echo 'vm.dirty_ratio = 80' >> /etc/sysctl.conf
          echo 'vm.dirty_background_ratio = 5' >> /etc/sysctl.conf
          echo 'vm.dirty_expire_centisecs = 12000' >> /etc/sysctl.conf
          
          # Apply sysctl settings
          sysctl -p
          
          # Setup huge pages
          echo 32768 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
          echo 64 > /sys/kernel/mm/hugepages/hugepages-1048576kB/nr_hugepages
          
          # IRQ affinity optimization
          /scripts/optimize_irq_affinity.sh
          
          # Keep container running
          tail -f /dev/null
        volumeMounts:
        - name: sys
          mountPath: /sys
        - name: proc
          mountPath: /proc
        - name: etc-sysctl
          mountPath: /etc/sysctl.conf
        - name: scripts
          mountPath: /scripts
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
      volumes:
      - name: sys
        hostPath:
          path: /sys
      - name: proc
        hostPath:
          path: /proc
      - name: etc-sysctl
        hostPath:
          path: /etc/sysctl.conf
      - name: scripts
        configMap:
          name: performance-scripts
          defaultMode: 0755

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: performance-scripts
  namespace: kube-system
data:
  optimize_irq_affinity.sh: |
    #!/bin/bash
    # Optimize IRQ affinity for network interfaces
    
    # Get number of CPUs
    CPUS=$(nproc)
    
    # Set IRQ affinity for network interfaces
    for irq in $(grep eth /proc/interrupts | cut -d: -f1); do
      # Distribute IRQs across available CPUs
      cpu=$((irq % CPUS))
      echo $((1 << cpu)) > /proc/irq/$irq/smp_affinity
      echo "Set IRQ $irq affinity to CPU $cpu"
    done
    
    # Optimize RPS (Receive Packet Steering)
    for iface in $(ls /sys/class/net/ | grep -E '^eth|^ens'); do
      # Set RPS to use all CPUs
      echo $((2**CPUS - 1)) > /sys/class/net/$iface/queues/rx-0/rps_cpus
      echo "Set RPS for $iface to use all CPUs"
    done

---
# Node feature discovery for performance optimization
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-feature-discovery
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: node-feature-discovery
  template:
    metadata:
      labels:
        app: node-feature-discovery
    spec:
      hostNetwork: true
      containers:
      - name: nfd-worker
        image: k8s.gcr.io/nfd/node-feature-discovery:v0.14.2
        command:
        - "nfd-worker"
        args:
        - "--sleep-interval=60s"
        - "--server=nfd-master:8080"
        - "--sources=cpu,memory,network,storage,system,custom"
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop: ["ALL"]
          readOnlyRootFilesystem: true
          runAsNonRoot: true
        volumeMounts:
        - name: host-boot
          mountPath: "/host-boot"
          readOnly: true
        - name: host-os-release
          mountPath: "/host-etc/os-release"
          readOnly: true
        - name: host-sys
          mountPath: "/host-sys"
          readOnly: true
        - name: host-usr-share
          mountPath: "/host-usr/share"
          readOnly: true
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
          limits:
            cpu: 100m
            memory: 128Mi
      volumes:
      - name: host-boot
        hostPath:
          path: "/boot"
      - name: host-os-release
        hostPath:
          path: "/etc/os-release"
      - name: host-sys
        hostPath:
          path: "/sys"
      - name: host-usr-share
        hostPath:
          path: "/usr/share"
```

### Advanced Scheduling for Performance

```yaml
# performance-scheduling.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-performance
value: 1000
globalDefault: false
description: "High performance workloads with strict resource requirements"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: latency-critical
value: 1500
globalDefault: false
description: "Ultra-low latency workloads"

---
# Custom scheduler for performance workloads
apiVersion: apps/v1
kind: Deployment
metadata:
  name: performance-scheduler
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: performance-scheduler
  template:
    metadata:
      labels:
        app: performance-scheduler
    spec:
      serviceAccountName: performance-scheduler
      containers:
      - name: scheduler
        image: custom/performance-scheduler:v1.0.0
        command:
        - /usr/local/bin/kube-scheduler
        - --config=/etc/kubernetes/scheduler-config.yaml
        - --v=2
        ports:
        - containerPort: 10259
        volumeMounts:
        - name: config
          mountPath: /etc/kubernetes
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
      volumes:
      - name: config
        configMap:
          name: performance-scheduler-config

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: performance-scheduler-config
  namespace: kube-system
data:
  scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1beta3
    kind: KubeSchedulerConfiguration
    profiles:
    - schedulerName: performance-scheduler
      plugins:
        score:
          enabled:
          - name: NodeResourcesFit
            weight: 50
          - name: NodeAffinity
            weight: 30
          - name: PerformanceAware
            weight: 100
          disabled:
          - name: ImageLocality  # Disable for consistent performance
        filter:
          enabled:
          - name: NodeResourcesFit
          - name: NodeAffinity
          - name: PerformanceNodeFilter
      pluginConfig:
      - name: NodeResourcesFit
        args:
          scoringStrategy:
            type: LeastAllocated
            resources:
            - name: cpu
              weight: 1
            - name: memory
              weight: 1
      - name: PerformanceAware
        args:
          cpuArchitecture: "x86_64"
          preferHighFrequency: true
          preferDedicatedCores: true
          avoidSharedNodes: true
      - name: PerformanceNodeFilter
        args:
          requiredFeatures:
          - "cpu.topology"
          - "network.sriov"
          preferredFeatures:
          - "hugepages"
          - "numa"

---
# High-performance workload with optimized scheduling
apiVersion: apps/v1
kind: Deployment
metadata:
  name: high-performance-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: high-performance-app
  template:
    metadata:
      labels:
        app: high-performance-app
        performance-tier: "high"
    spec:
      schedulerName: performance-scheduler
      priorityClassName: high-performance
      
      # NUMA and CPU affinity
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: node-type
                operator: In
                values: ["high-performance"]
              - key: cpu-optimized
                operator: In
                values: ["true"]
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: high-performance-app
            topologyKey: "kubernetes.io/hostname"
      
      # Resource specifications for guaranteed QoS
      containers:
      - name: app
        image: company/high-performance-app:v1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: GOMAXPROCS
          value: "8"  # Match CPU allocation
        - name: GOGC
          value: "100"  # Optimize GC
        - name: JVM_OPTS
          value: "-XX:+UseG1GC -XX:MaxGCPauseMillis=200 -XX:+UseStringDeduplication"
        resources:
          requests:
            cpu: "8"      # Guaranteed CPU cores
            memory: "16Gi" # Guaranteed memory
            hugepages-1Gi: "8Gi"  # Use huge pages
          limits:
            cpu: "8"      # Same as requests for guaranteed QoS
            memory: "16Gi"
            hugepages-1Gi: "8Gi"
        
        # Optimized probes for minimal performance impact
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 30
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 10
          timeoutSeconds: 3
        
        # Security context for performance
        securityContext:
          capabilities:
            add: ["SYS_NICE", "IPC_LOCK"]  # For memory locking and process priority
          allowPrivilegeEscalation: false
        
        volumeMounts:
        - name: hugepages
          mountPath: /hugepages
        - name: tmpfs-cache
          mountPath: /tmp/cache
      
      volumes:
      - name: hugepages
        emptyDir:
          medium: HugePages-1Gi
      - name: tmpfs-cache
        emptyDir:
          medium: Memory
          sizeLimit: 2Gi
      
      # Disable service account token mounting for security
      automountServiceAccountToken: false
```

## 🚀 Application-Level Performance Optimization

### Advanced JVM and Runtime Tuning

```yaml
# jvm-optimization.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: jvm-performance-config
  namespace: production
data:
  jvm-options.conf: |
    # Heap configuration
    -Xms8g
    -Xmx8g
    -XX:NewRatio=1
    -XX:SurvivorRatio=8
    
    # Garbage Collection - G1
    -XX:+UseG1GC
    -XX:MaxGCPauseMillis=200
    -XX:G1HeapRegionSize=16m
    -XX:G1MixedGCCountTarget=8
    -XX:InitiatingHeapOccupancyPercent=35
    -XX:G1MixedGCLiveThresholdPercent=85
    -XX:G1RSetUpdatingPauseTimePercent=5
    -XX:G1OldCSetRegionThresholdPercent=20
    
    # Memory optimization
    -XX:+UseStringDeduplication
    -XX:+OptimizeStringConcat
    -XX:+UseCompressedOops
    -XX:+UseCompressedClassPointers
    
    # Performance tuning
    -XX:+UseFastUnorderedTimeStamps
    -XX:+AggressiveOpts
    -XX:+UseFastAccessorMethods
    -XX:+UnlockExperimentalVMOptions
    -XX:+UseCGroupMemoryLimitForHeap
    
    # JIT Compilation
    -XX:+TieredCompilation
    -XX:TieredStopAtLevel=4
    -XX:CompileThreshold=1000
    -XX:Tier3CompileThreshold=2000
    -XX:Tier4CompileThreshold=15000
    
    # Large pages
    -XX:+UseLargePages
    -XX:LargePageSizeInBytes=1g
    
    # Performance monitoring
    -XX:+PrintGC
    -XX:+PrintGCDetails
    -XX:+PrintGCTimeStamps
    -XX:+UseGCLogFileRotation
    -XX:NumberOfGCLogFiles=5
    -XX:GCLogFileSize=10M
    -Xloggc:/var/log/gc.log
    
    # Flight recorder for production profiling
    -XX:+FlightRecorder
    -XX:StartFlightRecording=duration=60s,filename=/var/log/flight-recorder.jfr
    
    # Native memory tracking
    -XX:NativeMemoryTracking=detail

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-high-performance
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: java-high-performance
  template:
    metadata:
      labels:
        app: java-high-performance
        performance-profile: "high-throughput"
    spec:
      priorityClassName: high-performance
      
      initContainers:
      - name: jvm-warmup
        image: company/java-app:v1.0.0
        command:
        - /bin/bash
        - -c
        - |
          # JVM warmup to trigger JIT compilation
          echo "Starting JVM warmup..."
          java -XX:+TieredCompilation -XX:TieredStopAtLevel=4 \
               -cp /app/app.jar com.company.WarmupRunner
          echo "JVM warmup completed"
        resources:
          requests:
            cpu: 2
            memory: 4Gi
          limits:
            cpu: 4
            memory: 8Gi
      
      containers:
      - name: app
        image: company/java-app:v1.0.0
        ports:
        - containerPort: 8080
        - containerPort: 9090  # JMX monitoring
        env:
        - name: JAVA_OPTS
          value: "@/etc/jvm/jvm-options.conf -Djava.security.egd=file:/dev/./urandom"
        - name: SPRING_PROFILES_ACTIVE
          value: "production,performance"
        - name: SERVER_TOMCAT_MAX_THREADS
          value: "400"
        - name: SERVER_TOMCAT_MIN_SPARE_THREADS
          value: "50"
        - name: HIKARI_MAXIMUM_POOL_SIZE
          value: "50"
        - name: HIKARI_MINIMUM_IDLE
          value: "10"
        
        # Guaranteed resources for consistent performance
        resources:
          requests:
            cpu: "4"
            memory: "8Gi"
            hugepages-1Gi: "4Gi"
          limits:
            cpu: "4"
            memory: "8Gi"
            hugepages-1Gi: "4Gi"
        
        volumeMounts:
        - name: jvm-config
          mountPath: /etc/jvm
        - name: gc-logs
          mountPath: /var/log
        - name: hugepages
          mountPath: /hugepages
        - name: tmp-performance
          mountPath: /tmp
        
        # Optimized health checks
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 30
          timeoutSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
        
        # Performance and monitoring ports
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 9090
          name: jmx
        - containerPort: 8778
          name: jolokia
      
      volumes:
      - name: jvm-config
        configMap:
          name: jvm-performance-config
      - name: gc-logs
        emptyDir:
          sizeLimit: 1Gi
      - name: hugepages
        emptyDir:
          medium: HugePages-1Gi
      - name: tmp-performance
        emptyDir:
          medium: Memory
          sizeLimit: 2Gi

---
# JVM monitoring and profiling
apiVersion: v1
kind: Service
metadata:
  name: java-app-jmx
  namespace: production
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8778"
    prometheus.io/path: "/jolokia/read/java.lang:type=*"
spec:
  selector:
    app: java-high-performance
  ports:
  - name: jmx
    port: 9090
    targetPort: 9090
  - name: jolokia
    port: 8778
    targetPort: 8778
```

### High-Performance Go Applications

```yaml
# go-optimization.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: go-performance-config
  namespace: production
data:
  go-config.env: |
    # Runtime optimization
    GOGC=100
    GOMEMLIMIT=6GiB
    GOMAXPROCS=8
    GOTRACEBACK=none
    
    # Network optimization
    GODEBUG=netdns=go
    
    # Performance tuning
    GO_ENABLE_ASYNC_PREEMPTION=1

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-high-performance
  namespace: production
spec:
  replicas: 5
  selector:
    matchLabels:
      app: go-high-performance
  template:
    metadata:
      labels:
        app: go-high-performance
        performance-optimized: "true"
    spec:
      priorityClassName: high-performance
      
      containers:
      - name: app
        image: company/go-app:v1.0.0
        ports:
        - containerPort: 8080
        - containerPort: 6060  # pprof
        
        envFrom:
        - configMapRef:
            name: go-performance-config
        
        env:
        - name: PORT
          value: "8080"
        - name: WORKER_POOL_SIZE
          value: "1000"
        - name: BUFFER_SIZE
          value: "65536"
        - name: ENABLE_PPROF
          value: "true"
        - name: LOG_LEVEL
          value: "warn"  # Reduce logging overhead
        
        # CPU and memory optimization
        resources:
          requests:
            cpu: "4"
            memory: "8Gi"
          limits:
            cpu: "4"
            memory: "8Gi"
        
        # Startup optimization
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
        
        # Performance profiling endpoint
        ports:
        - containerPort: 8080
          name: http
        - containerPort: 6060
          name: pprof
        
        volumeMounts:
        - name: tmp-fast
          mountPath: /tmp
      
      volumes:
      - name: tmp-fast
        emptyDir:
          medium: Memory
          sizeLimit: 1Gi

---
# Performance testing service
apiVersion: v1
kind: Service
metadata:
  name: go-app-perf
  namespace: production
  annotations:
    performance.kubernetes.io/profile: "enabled"
spec:
  selector:
    app: go-high-performance
  ports:
  - name: http
    port: 80
    targetPort: 8080
  - name: pprof
    port: 6060
    targetPort: 6060
```

## 🌐 Network Performance Optimization

### High-Performance Networking

```yaml
# network-optimization.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: network-performance-config
  namespace: kube-system
data:
  cni-config.json: |
    {
      "cniVersion": "0.4.0",
      "name": "high-performance-net",
      "plugins": [
        {
          "type": "bridge",
          "bridge": "cni0",
          "isGateway": true,
          "ipMasq": true,
          "promiscMode": true,
          "ipam": {
            "type": "host-local",
            "subnet": "10.244.0.0/16",
            "routes": [
              { "dst": "0.0.0.0/0" }
            ]
          }
        },
        {
          "type": "portmap",
          "capabilities": {
            "portMappings": true
          }
        },
        {
          "type": "bandwidth",
          "capabilities": {
            "bandwidth": true
          }
        },
        {
          "type": "tuning",
          "capabilities": {
            "tuning": true
          },
          "sysctl": {
            "net.core.somaxconn": "65535",
            "net.core.netdev_max_backlog": "5000",
            "net.ipv4.tcp_congestion_control": "bbr"
          }
        }
      ]
    }

---
# SR-IOV Network Node Policy
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetworkNodePolicy
metadata:
  name: high-performance-sriov
  namespace: sriov-network-operator
spec:
  nodeSelector:
    feature.node.kubernetes.io/network-sriov.capable: "true"
  numVfs: 8
  nicSelector:
    deviceID: "1017"
    rootDevices:
    - "0000:86:00.0"
    vendor: "15b3"
  deviceType: "netdevice"
  isRdma: false

---
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetwork
metadata:
  name: high-performance-net
  namespace: sriov-network-operator
spec:
  resourceName: high_performance_nic
  networkNamespace: production
  ipam: |
    {
      "type": "static",
      "addresses": [
        {
          "address": "192.168.1.0/24",
          "gateway": "192.168.1.1"
        }
      ]
    }

---
# High-performance network pod
apiVersion: apps/v1
kind: Deployment
metadata:
  name: network-intensive-app
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: network-intensive-app
  template:
    metadata:
      labels:
        app: network-intensive-app
      annotations:
        k8s.v1.cni.cncf.io/networks: |
          [
            {
              "name": "high-performance-net",
              "namespace": "production"
            }
          ]
    spec:
      priorityClassName: high-performance
      
      containers:
      - name: app
        image: company/network-app:v1.0.0
        ports:
        - containerPort: 8080
        - containerPort: 9090
        
        env:
        - name: NETWORK_BUFFER_SIZE
          value: "1048576"  # 1MB buffers
        - name: SO_REUSEPORT
          value: "true"
        - name: TCP_NODELAY
          value: "true"
        - name: TCP_KEEPALIVE
          value: "true"
        
        resources:
          requests:
            cpu: "2"
            memory: "4Gi"
            intel.com/sriov_high_performance_nic: "1"
          limits:
            cpu: "2"
            memory: "4Gi"
            intel.com/sriov_high_performance_nic: "1"
        
        securityContext:
          capabilities:
            add: ["NET_ADMIN", "NET_RAW"]
        
        volumeMounts:
        - name: hugepages
          mountPath: /hugepages
      
      volumes:
      - name: hugepages
        emptyDir:
          medium: HugePages-2Mi

---
# Network policy for high-performance traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: high-performance-network-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: network-intensive-app
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: production
    ports:
    - protocol: TCP
      port: 8080
    - protocol: TCP
      port: 9090
  egress:
  - to: []  # Allow all egress for performance
```

### Advanced Load Balancing

```yaml
# advanced-load-balancing.yaml
apiVersion: v1
kind: Service
metadata:
  name: high-performance-service
  namespace: production
  annotations:
    # Advanced load balancing configuration
    service.beta.kubernetes.io/load-balancer-source-ranges: "0.0.0.0/0"
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
    service.beta.kubernetes.io/aws-load-balancer-connection-draining-enabled: "true"
    service.beta.kubernetes.io/aws-load-balancer-connection-draining-timeout: "300"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-healthy-threshold: "2"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-unhealthy-threshold: "2"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-interval: "10"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-timeout: "5"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-protocol: "TCP"
    # Connection optimization
    service.beta.kubernetes.io/aws-load-balancer-connection-idle-timeout: "60"
    service.beta.kubernetes.io/aws-load-balancer-proxy-protocol: "*"
spec:
  type: LoadBalancer
  externalTrafficPolicy: Local  # Preserve source IP
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 300
  selector:
    app: high-performance-app
  ports:
  - name: http
    port: 80
    targetPort: 8080
    protocol: TCP
  - name: https
    port: 443
    targetPort: 8443
    protocol: TCP

---
# Istio VirtualService for advanced traffic management
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: high-performance-vs
  namespace: production
spec:
  hosts:
  - high-performance-service
  http:
  - match:
    - headers:
        priority:
          exact: "high"
    route:
    - destination:
        host: high-performance-service
        subset: premium
      weight: 100
    timeout: 1s
    retries:
      attempts: 3
      perTryTimeout: 300ms
      retryOn: 5xx,reset,connect-failure,refused-stream
  - route:
    - destination:
        host: high-performance-service
        subset: standard
      weight: 100
    timeout: 5s

---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: high-performance-dr
  namespace: production
spec:
  host: high-performance-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1000
        connectTimeout: 30s
        keepAlive:
          time: 7200s
          interval: 75s
      http:
        http1MaxPendingRequests: 1000
        http2MaxRequests: 1000
        maxRequestsPerConnection: 100
        maxRetries: 3
        consecutiveGatewayErrors: 50
        interval: 30s
        baseEjectionTime: 30s
        maxEjectionPercent: 50
        minHealthPercent: 30
        splitExternalLocalOriginErrors: false
    loadBalancer:
      simple: LEAST_CONN
      consistentHash:
        httpHeaderName: "x-user-id"
    outlierDetection:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
      minHealthPercent: 50
      splitExternalLocalOriginErrors: false
  subsets:
  - name: premium
    labels:
      tier: premium
    trafficPolicy:
      connectionPool:
        tcp:
          maxConnections: 2000
  - name: standard
    labels:
      tier: standard
```

## 💾 Storage Performance Optimization

### High-Performance Storage Configuration

```yaml
# storage-optimization.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ultra-high-performance
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"
provisioner: ebs.csi.aws.com
parameters:
  type: io2
  iops: "64000"
  throughput: "1000"
  encrypted: "true"
  fsType: ext4
  # Performance optimizations
  mountOptions: |
    - noatime
    - nodiratime
    - data=writeback
    - barrier=0
    - nobh
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Retain

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nvme-local-ssd
provisioner: kubernetes.io/no-provisioner
parameters:
  fsType: ext4
  mountOptions: |
    - noatime
    - nodiratime
    - data=writeback
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: false

---
# High-performance database with optimized storage
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: high-performance-db
  namespace: production
spec:
  serviceName: high-performance-db
  replicas: 3
  selector:
    matchLabels:
      app: high-performance-db
  template:
    metadata:
      labels:
        app: high-performance-db
    spec:
      priorityClassName: high-performance
      
      # Anti-affinity for performance isolation
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: high-performance-db
            topologyKey: "kubernetes.io/hostname"
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: storage-optimized
                operator: In
                values: ["true"]
      
      containers:
      - name: postgres
        image: postgres:15-alpine
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_DB
          value: "high_performance_db"
        - name: POSTGRES_USER
          value: "postgres"
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-credentials
              key: password
        - name: PGDATA
          value: "/var/lib/postgresql/data/pgdata"
        
        # PostgreSQL performance configuration
        command:
        - postgres
        - -c
        - shared_buffers=2GB
        - -c
        - effective_cache_size=6GB
        - -c
        - maintenance_work_mem=512MB
        - -c
        - checkpoint_completion_target=0.9
        - -c
        - wal_buffers=16MB
        - -c
        - default_statistics_target=100
        - -c
        - random_page_cost=1.1
        - -c
        - effective_io_concurrency=200
        - -c
        - work_mem=64MB
        - -c
        - min_wal_size=1GB
        - -c
        - max_wal_size=4GB
        - -c
        - max_worker_processes=8
        - -c
        - max_parallel_workers_per_gather=4
        - -c
        - max_parallel_workers=8
        - -c
        - max_parallel_maintenance_workers=4
        
        resources:
          requests:
            cpu: "4"
            memory: "8Gi"
          limits:
            cpu: "4"
            memory: "8Gi"
        
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
        - name: postgres-wal
          mountPath: /var/lib/postgresql/wal
        - name: tmpfs
          mountPath: /tmp
        
        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - exec pg_isready -U postgres -h 127.0.0.1 -p 5432
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
        readinessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - exec pg_isready -U postgres -h 127.0.0.1 -p 5432
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
      
      volumes:
      - name: tmpfs
        emptyDir:
          medium: Memory
          sizeLimit: 1Gi
  
  volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: ultra-high-performance
      resources:
        requests:
          storage: 100Gi
  - metadata:
      name: postgres-wal
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: nvme-local-ssd
      resources:
        requests:
          storage: 50Gi

---
# Database connection pooler for performance
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pgbouncer
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: pgbouncer
  template:
    metadata:
      labels:
        app: pgbouncer
    spec:
      containers:
      - name: pgbouncer
        image: pgbouncer/pgbouncer:1.20.1
        ports:
        - containerPort: 5432
        env:
        - name: DATABASES_HOST
          value: "high-performance-db"
        - name: DATABASES_PORT
          value: "5432"
        - name: DATABASES_USER
          value: "postgres"
        - name: DATABASES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-credentials
              key: password
        - name: DATABASES_DBNAME
          value: "high_performance_db"
        - name: POOL_MODE
          value: "transaction"
        - name: SERVER_RESET_QUERY
          value: "DISCARD ALL"
        - name: MAX_CLIENT_CONN
          value: "1000"
        - name: DEFAULT_POOL_SIZE
          value: "100"
        - name: MIN_POOL_SIZE
          value: "10"
        - name: RESERVE_POOL_SIZE
          value: "10"
        - name: RESERVE_POOL_TIMEOUT
          value: "5"
        - name: MAX_DB_CONNECTIONS
          value: "100"
        - name: MAX_USER_CONNECTIONS
          value: "100"
        - name: SERVER_ROUND_ROBIN
          value: "1"
        - name: IGNORE_STARTUP_PARAMETERS
          value: "extra_float_digits"
        - name: SERVER_IDLE_TIMEOUT
          value: "600"
        - name: SERVER_CONNECT_TIMEOUT
          value: "15"
        - name: SERVER_LOGIN_RETRY
          value: "15"
        - name: QUERY_TIMEOUT
          value: "0"
        - name: QUERY_WAIT_TIMEOUT
          value: "120"
        - name: CLIENT_IDLE_TIMEOUT
          value: "0"
        - name: CLIENT_LOGIN_TIMEOUT
          value: "60"
        - name: AUTODB_IDLE_TIMEOUT
          value: "3600"
        - name: DNS_MAX_TTL
          value: "15"
        - name: DNS_ZONE_CHECK_PERIOD
          value: "0"
        - name: DNS_NXDOMAIN_TTL
          value: "15"
        
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 1000m
            memory: 1Gi
```

## 🔍 Performance Monitoring and Profiling

### Comprehensive Performance Monitoring

```yaml
# performance-monitoring.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: performance-monitoring-config
  namespace: monitoring
data:
  performance-rules.yaml: |
    groups:
    - name: performance-monitoring
      interval: 10s
      rules:
      # CPU performance metrics
      - record: cpu:utilization:avg5m
        expr: 100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
      
      - record: cpu:saturation:avg5m
        expr: avg by (instance) (node_load5) / count by (instance) (count by (cpu) (node_cpu_seconds_total{mode="idle"}))
      
      # Memory performance metrics
      - record: memory:utilization:ratio
        expr: 1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
      
      - record: memory:pressure:rate5m
        expr: rate(node_pressure_memory_stalled_seconds_total[5m])
      
      # Network performance metrics
      - record: network:throughput:receive_mbps
        expr: rate(node_network_receive_bytes_total[5m]) * 8 / 1024 / 1024
      
      - record: network:throughput:transmit_mbps
        expr: rate(node_network_transmit_bytes_total[5m]) * 8 / 1024 / 1024
      
      - record: network:errors:rate5m
        expr: rate(node_network_receive_errs_total[5m]) + rate(node_network_transmit_errs_total[5m])
      
      # Storage performance metrics
      - record: storage:iops:read
        expr: rate(node_disk_reads_completed_total[5m])
      
      - record: storage:iops:write
        expr: rate(node_disk_writes_completed_total[5m])
      
      - record: storage:latency:read_ms
        expr: rate(node_disk_read_time_seconds_total[5m]) / rate(node_disk_reads_completed_total[5m]) * 1000
      
      - record: storage:latency:write_ms
        expr: rate(node_disk_write_time_seconds_total[5m]) / rate(node_disk_writes_completed_total[5m]) * 1000
      
      # Application performance metrics
      - record: app:response_time:p95
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
      
      - record: app:throughput:rps
        expr: rate(http_requests_total[5m])
      
      - record: app:error_rate:5m
        expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])

---
# Performance alerting rules
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: performance-alerts
  namespace: monitoring
spec:
  groups:
  - name: performance-alerts
    rules:
    - alert: HighCPUUtilization
      expr: cpu:utilization:avg5m > 80
      for: 5m
      labels:
        severity: warning
        category: performance
      annotations:
        summary: "High CPU utilization on {{ $labels.instance }}"
        description: "CPU utilization is {{ $value }}% on {{ $labels.instance }}"
    
    - alert: HighMemoryPressure
      expr: memory:pressure:rate5m > 0.1
      for: 2m
      labels:
        severity: critical
        category: performance
      annotations:
        summary: "High memory pressure on {{ $labels.instance }}"
        description: "Memory pressure rate is {{ $value }} on {{ $labels.instance }}"
    
    - alert: HighStorageLatency
      expr: storage:latency:read_ms > 100 or storage:latency:write_ms > 100
      for: 5m
      labels:
        severity: warning
        category: performance
      annotations:
        summary: "High storage latency on {{ $labels.instance }}"
        description: "Storage latency is above 100ms on {{ $labels.instance }}"
    
    - alert: HighApplicationLatency
      expr: app:response_time:p95 > 1
      for: 2m
      labels:
        severity: critical
        category: performance
      annotations:
        summary: "High application response time"
        description: "95th percentile response time is {{ $value }}s"
    
    - alert: HighErrorRate
      expr: app:error_rate:5m > 0.05
      for: 5m
      labels:
        severity: critical
        category: performance
      annotations:
        summary: "High application error rate"
        description: "Error rate is {{ $value }} ({{ $value | humanizePercentage }})"

---
# Performance profiling tools deployment
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: performance-profiler
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: performance-profiler
  template:
    metadata:
      labels:
        app: performance-profiler
    spec:
      hostNetwork: true
      hostPID: true
      tolerations:
      - operator: Exists
      containers:
      - name: profiler
        image: custom/performance-profiler:v1.0.0
        command:
        - /bin/bash
        - -c
        - |
          #!/bin/bash
          
          # Install performance tools
          apk add --no-cache perf htop iotop tcpdump
          
          # Continuous profiling
          while true; do
            # CPU profiling
            perf record -F 99 -a -g sleep 60
            perf script > /shared/perf-$(date +%s).out
            
            # Memory profiling
            echo "$(date): Memory usage" >> /shared/memory-$(date +%Y%m%d).log
            cat /proc/meminfo >> /shared/memory-$(date +%Y%m%d).log
            
            # Network profiling
            ss -tuln > /shared/network-$(date +%s).out
            
            sleep 300  # Profile every 5 minutes
          done
        securityContext:
          privileged: true
        volumeMounts:
        - name: proc
          mountPath: /host/proc
          readOnly: true
        - name: sys
          mountPath: /host/sys
          readOnly: true
        - name: shared-data
          mountPath: /shared
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
      volumes:
      - name: proc
        hostPath:
          path: /proc
      - name: sys
        hostPath:
          path: /sys
      - name: shared-data
        hostPath:
          path: /var/lib/performance-data
```

## 🧪 Performance Testing and Load Testing

### Comprehensive Load Testing Framework

```yaml
# load-testing.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: load-test-scenarios
  namespace: testing
data:
  baseline-test.js: |
    import http from 'k6/http';
    import { check, sleep } from 'k6';
    import { Rate } from 'k6/metrics';
    
    export let errorRate = new Rate('errors');
    
    export let options = {
      stages: [
        { duration: '5m', target: 100 },   // Ramp up
        { duration: '10m', target: 100 },  // Stay at 100 users
        { duration: '5m', target: 200 },   // Ramp up to 200
        { duration: '10m', target: 200 },  // Stay at 200 users
        { duration: '5m', target: 0 },     // Ramp down
      ],
      thresholds: {
        http_req_duration: ['p(95)<500'],  // 95% under 500ms
        http_req_failed: ['rate<0.01'],    // Error rate under 1%
        errors: ['rate<0.01'],
      },
    };
    
    export default function() {
      let response = http.get('http://high-performance-service/api/health');
      
      check(response, {
        'status is 200': (r) => r.status === 200,
        'response time < 500ms': (r) => r.timings.duration < 500,
      }) || errorRate.add(1);
      
      sleep(1);
    }

  stress-test.js: |
    import http from 'k6/http';
    import { check } from 'k6';
    
    export let options = {
      stages: [
        { duration: '2m', target: 500 },   // Ramp up to 500 users
        { duration: '5m', target: 500 },   // Stay at 500 users
        { duration: '2m', target: 1000 },  // Ramp up to 1000
        { duration: '5m', target: 1000 },  // Stay at 1000 users
        { duration: '2m', target: 2000 },  // Ramp up to 2000
        { duration: '5m', target: 2000 },  // Stay at 2000 users
        { duration: '10m', target: 0 },    // Ramp down
      ],
      thresholds: {
        http_req_duration: ['p(99)<2000'], // 99% under 2s
        http_req_failed: ['rate<0.05'],    // Error rate under 5%
      },
    };
    
    export default function() {
      let response = http.get('http://high-performance-service/api/data');
      
      check(response, {
        'status is not 500': (r) => r.status !== 500,
      });
    }

  spike-test.js: |
    import http from 'k6/http';
    import { check } from 'k6';
    
    export let options = {
      stages: [
        { duration: '1m', target: 100 },   // Normal load
        { duration: '30s', target: 2000 }, // Sudden spike
        { duration: '1m', target: 2000 },  // Stay at spike
        { duration: '30s', target: 100 },  // Return to normal
        { duration: '2m', target: 100 },   // Normal load
      ],
    };
    
    export default function() {
      let response = http.get('http://high-performance-service/api/search');
      
      check(response, {
        'status is 200': (r) => r.status === 200,
      });
    }

---
apiVersion: batch/v1
kind: Job
metadata:
  name: performance-baseline-test
  namespace: testing
spec:
  parallelism: 10
  completions: 10
  template:
    spec:
      containers:
      - name: k6
        image: grafana/k6:latest
        command:
        - k6
        - run
        - --out
        - influxdb=http://influxdb.monitoring.svc.cluster.local:8086/k6
        - /scripts/baseline-test.js
        env:
        - name: K6_INFLUXDB_ORGANIZATION
          value: "performance"
        - name: K6_INFLUXDB_BUCKET
          value: "k6"
        - name: K6_INFLUXDB_TOKEN
          valueFrom:
            secretKeyRef:
              name: influxdb-credentials
              key: token
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 1000m
            memory: 1Gi
        volumeMounts:
        - name: test-scripts
          mountPath: /scripts
      volumes:
      - name: test-scripts
        configMap:
          name: load-test-scenarios
      restartPolicy: Never

---
# Continuous performance testing
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-performance-test
  namespace: testing
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: performance-test-runner
            image: custom/performance-test-runner:v1.0.0
            command:
            - /bin/bash
            - -c
            - |
              #!/bin/bash
              set -e
              
              echo "Starting nightly performance test..."
              
              # Run baseline test
              k6 run --out influxdb=http://influxdb.monitoring.svc.cluster.local:8086/k6 \
                     /scripts/baseline-test.js
              
              # Run stress test
              k6 run --out influxdb=http://influxdb.monitoring.svc.cluster.local:8086/k6 \
                     /scripts/stress-test.js
              
              # Run spike test
              k6 run --out influxdb=http://influxdb.monitoring.svc.cluster.local:8086/k6 \
                     /scripts/spike-test.js
              
              # Generate performance report
              python3 /scripts/generate_performance_report.py
              
              # Send results
              curl -X POST "$SLACK_WEBHOOK" \
                -H 'Content-type: application/json' \
                -d "{\"text\":\"Nightly performance test completed. Check dashboard for results.\"}"
              
              echo "Performance test completed successfully"
            env:
            - name: SLACK_WEBHOOK
              valueFrom:
                secretKeyRef:
                  name: notification-secrets
                  key: slack-webhook
            resources:
              requests:
                cpu: 1000m
                memory: 1Gi
              limits:
                cpu: 2000m
                memory: 2Gi
            volumeMounts:
            - name: test-scripts
              mountPath: /scripts
          volumes:
          - name: test-scripts
            configMap:
              name: load-test-scenarios
          restartPolicy: Never
```

## 📝 Next Steps

Continue your Kubernetes mastery with:

- [Enterprise Patterns](./19-enterprise-patterns.md) - Multi-tenancy, governance, and enterprise architecture patterns
- [Certification Prep](./20-certification-prep.md) - CKA, CKAD, CKS preparation with practice exams

---

**💡 Key Takeaway**: Performance optimization is a continuous process that requires systematic measurement, analysis, and tuning at every layer—from infrastructure and networking to applications and databases. Combine automated monitoring with regular load testing to maintain optimal performance as your system scales.