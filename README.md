# setup-k3d-with-docker-engine-docker-compose-kubectl-1server-1-agent
setup k3d with docker engine docker compose kubectl 1server 1 agent

#cloud-config

package_update: true
package_upgrade: true

packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release

runcmd:
  # -----------------------------
  # Disable Swap
  # -----------------------------
  - swapoff -a
  - sed -i '/ swap / s/^/#/' /etc/fstab

  # -----------------------------
  # Install Docker Engine
  # -----------------------------
  - curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
  - add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
  - apt-get update
  - apt-get install -y docker-ce docker-ce-cli containerd.io
  - systemctl enable docker
  - systemctl start docker

  # -----------------------------
  # Install Docker Compose
  # -----------------------------
  - mkdir -p /usr/local/lib/docker/cli-plugins
  - curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose
  - chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

  # -----------------------------
  # Install kubectl
  # -----------------------------
  - curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
  - install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

  # -----------------------------
  # Install k3d
  # -----------------------------
  - curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

  # -----------------------------
  # Disable Firewall (Lab use)
  # -----------------------------
  - systemctl stop ufw || true
  - systemctl disable ufw || true

  # -----------------------------
  # Create k3d Cluster with Port Mapping
  # -----------------------------
  - k3d cluster create mycluster \
      --servers 1 \
      --agents 1 \
      -p "8080:80@loadbalancer" \
      -p "8443:443@loadbalancer"

  # -----------------------------
  # Verify Cluster
  # -----------------------------
  - kubectl get nodes
