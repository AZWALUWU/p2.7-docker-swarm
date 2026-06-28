# Docker Swarm: Multi-Node Container Orchestration

A comprehensive, production-grade hands-on project demonstrating multi-node container orchestration using Docker Swarm. This project simulates a 3-node cluster (1 Manager, 2 Workers) locally using a lightweight Docker-in-Docker (DinD) architecture to implement high availability, dynamic scaling, rolling updates, and fault-tolerant rollbacks.

---

## 👥 System Architecture Diagram

```text
                      +---------------------------------------------------+
                      |               LOCAL HOST MACHINE                  |
                      |  Custom Bridge Network (Subnet: 172.20.0.0/16)    |
                      +---------------------------------------------------+
                                                |
         +--------------------------------------+--------------------------------------+
         |                                      |                                      |
         v                                      v                                      v
+-----------------------+              +-----------------------+              +-----------------------+
|     swarm-manager     |              |    swarm-worker-1     |              |    swarm-worker-2     |
|     (Leader Node)     |              |     (Worker Node)     |              |     (Worker Node)     |
|   IP: 172.20.0.10     |              |    IP: 172.20.0.11    |              |    IP: 172.20.0.12    |
+-----------------------+              +-----------------------+              +-----------------------+
|  - Swarm Orchestrator |              |  - Runs App Tasks     |              |  - Runs App Tasks     |
|  - Ingress Routing    |              |  - Overlay Network    |              |  - Overlay Network    |
+-----------------------+              +-----------------------+              +-----------------------+
         |                                      |                                      |
         +--------------------------------------+--------------------------------------+
                                                |
                                                v
                              +-----------------------------------+
                              |     Overlay Network (my-app-net)  |
                              |  Cross-Node Container Network     |
                              +-----------------------------------+
                                                |
                      +-------------------------+-------------------------+
                      |                         |                         |
                      v                         v                         v
           [Replica 1 / 4 / 5]             [Replica 2]               [Replica 3]
           Nginx Web Service            Nginx Web Service         Nginx Web Service

```

---

## 🛑 Problem Statement

In modern microservices architectures, deploying applications as standalone containers on a single host creates a single point of failure (SPOF). If the host machine goes down, or if an individual container crashes under intense traffic, the entire application becomes unavailable.

Furthermore, manual deployment processes create operational bottlenecks:

* Updating applications manually results in noticeable service downtime.
* Scaling resources during traffic spikes requires tedious manual container recreation and load-balancer re-configurations.
* Multi-host communication remains complex without unified networking layers.

Before adopting heavy-weight enterprise platforms like Kubernetes, there is a fundamental need to master core orchestration principles—such as node roles, desired states, state reconciliation, and zero-downtime updates—using a streamlined, accessible toolchain.

---

## 💡 Approach

To solve this problem without consuming heavy local hardware resources (like running multiple full VirtualBox VMs), a **Docker-in-Docker (DinD)** approach was executed.

1. **Infrastructure Mocking:** 3 independent Docker containers were launched via Docker Compose to serve as isolated virtual Linux hosts.
2. **Cluster Initalization:** Docker Swarm mode was initialized on the manager node, generating secure join tokens to bond the remaining worker containers into a coherent cluster.
3. **Decoupled Cross-Host Communication:** An Overlay network wrapper was established to let tasks safely exchange packets across multiple virtual engine boundaries.
4. **Declarative State Enforcement:** A dynamic web service was declared with a baseline replica target. Commands were executed to test runtime scaling, staggered rolling updates with timed propagation delays, and precise automated state rollbacks.

---

## 🛠️ Tech Stack & Justification

| Tool / Technology | Role in Project | Reason for Selection |
| --- | --- | --- |
| **Docker Engine** | Runtime Containerization | Industry standard for isolating dependencies into uniform, predictable execution layers. |
| **Docker Swarm** | Container Orchestration | Built directly into Docker Engine. Offers a low-overhead learning curve for state orchestration, replication, and software-defined overlay networking without Kubernetes overhead. |
| **Docker-in-Docker (DinD)** | Multi-Node Simulation | Spawns multiple independent Docker daemons inside lightweight containers. Eliminates the need for multiple high-resource VirtualBox VMs on a single development laptop. |
| **Docker Compose** | Local Infrastructure Provisioning | Allows defining and launching the entire 3-node base cluster architecture deterministically with a single `yaml` declaration. |
| **Nginx (1.23 & Alpine)** | Application Image | Provides a highly readable runtime environment to verify software-defined image upgrades and rollbacks via clear versioned tags. |

---

## 📝 Step-by-Step Implementation & Scripts

### Phase 1: Environment Provisioning (`docker-compose.yml`)

Create a root project directory and place the following configuration inside a file named `docker-compose.yml`. This defines our simulated multi-node network backbone.

```yaml
version: '3.8'

services:
  swarm-manager:
    image: docker:dind
    privileged: true
    volumes:
      - swarm-manager-data:/var/lib/docker
    networks:
      swarm-net:
        ipv4_address: 172.20.0.10
    command: [--experimental]

  swarm-worker-1:
    image: docker:dind
    privileged: true
    volumes:
      - swarm-worker-1-data:/var/lib/docker
    networks:
      swarm-net:
        ipv4_address: 172.20.0.11
    command: [--experimental]

  swarm-worker-2:
    image: docker:dind
    privileged: true
    volumes:
      - swarm-worker-2-data:/var/lib/docker
    networks:
      swarm-net:
        ipv4_address: 172.20.0.12
    command: [--experimental]

networks:
  swarm-net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16

volumes:
  swarm-manager-data:
  swarm-worker-1-data:
  swarm-worker-2-data:

```

**Execution Command:**
Run the following to construct the virtual infrastructure:

```bash
docker compose up -d
docker compose ps

```

*(Take Screenshot 1 here: Showing 3 DinD containers up and running)*

---

### Phase 2: Building the Swarm Cluster

#### 1. Initialize the Manager Node

Access the manager node shell and declare it as the Cluster Leader:

```bash
docker exec -it docker-swarm-cluster-swarm-manager-1 sh
docker swarm init --advertise-addr 172.20.0.10

```

*Copy the complete `docker swarm join --token ...` instruction generated in the console output.*

#### 2. Join Worker Nodes to Cluster

Open a new terminal window or exit the manager node, then run the join command inside both workers:

```bash
# Join Worker 1
docker exec -it docker-swarm-cluster-swarm-worker-1 sh
docker swarm join --token <COPIED_TOKEN_VALUE> 172.20.0.10:2377
exit

# Join Worker 2
docker exec -it docker-swarm-cluster-swarm-worker-2 sh
docker swarm join --token <COPIED_TOKEN_VALUE> 172.20.0.10:2377
exit

```

#### 3. Verify Cluster Integrity

Return to the manager container and inspect the unified cluster topology:

```bash
docker exec -it docker-swarm-cluster-swarm-manager-1 sh
docker node ls

```

*(Take Screenshot 2 here: Displaying 1 active Leader Manager and 2 Connected Ready Workers)*

---

### Phase 3: Overlay Network & Service Deployment

Run these commands inside the `swarm-manager` terminal to create a cross-host network and spin up a multi-replica service:

```bash
# Create an isolated multi-host overlay network
docker network create --driver overlay my-app-net

# Deploy a web service utilizing Nginx 1.23 with 2 explicit replica instances
docker service create \
  --name my-web-service \
  --replicas 2 \
  --network my-app-net \
  --publish published=8080,target=80 \
  nginx:1.23

# Inspect deployment placement across the node layout
docker service ps my-web-service

```

*(Take Screenshot 3 here: Showing two active tasks running smoothly across the cluster nodes)*

---

### Phase 4: Dynamic Scaling, Rolling Updates, and Rollbacks

Run these orchestration actions inside the `swarm-manager` container:

#### 1. On-Demand Elastic Scaling (Scale Up to 5)

```bash
docker service scale my-web-service=5
docker service ps my-web-service

```

#### 2. Zero-Downtime Rolling Update

Upgrade the image to `nginx:alpine` incrementally, processing 2 container tasks at a time with a 5-second buffer between waves:

```bash
docker service update \
  --image nginx:alpine \
  --update-parallelism 2 \
  --update-delay 5s \
  my-web-service

```

#### 3. Instant Disaster Rollback

Simulate an unexpected bug in production and instantly trigger an atomic rollback to the previous version (`nginx:1.23`):

```bash
docker service update --rollback my-web-service

# Print the comprehensive orchestrator history log
docker service ps my-web-service

```

*(Take Screenshot 4 here: Capturing the complete state history log showing historical Alpine components set to "Shutdown" alongside active Nginx 1.23 tasks back in a "Running" state)*

---

## 🧠 Lessons Learned

* **DinD Container Context Isolation:** Early on, trying to execute `docker node ls` from the laptop's host shell caused errors. Because Docker-in-Docker hosts run an isolated internal Docker daemon engine, commands must be piped or executed directly *inside* the manager container shell (`docker exec`).
* **Overlay Driver Context:** Standard `bridge` networks do not support multi-host engine coordination. If a service is deployed across multiple nodes without configuring an explicit `--driver overlay` network network wrapper, containers cannot route cross-node communication mesh payloads to each other natively.
* **Declarative vs Imperative States:** Traditional `docker run` sets up a standalone container that requires manual intervention if it breaks. Docker Swarm uses a declarative approach. If a node goes offline or a container drops, Swarm detects the discrepancy and automatically spins up a new replica on an available host to match the defined target state.
