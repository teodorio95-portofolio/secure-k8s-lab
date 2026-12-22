# Homelab: the lab on a real mini PC

The same GitOps tree as the k3d lab, running 24/7 on bare metal instead of
Docker on a laptop: Debian 13 + k3s on a **GMKtec NucBox M6 Ultra**
(Ryzen 5 7640HS, 32 GB DDR5, 1 TB NVMe, 2× 2.5 GbE), headless, managed from
the Mac over **Tailscale**.

| | k3d lab (`make up`) | homelab (`make homelab-up`) |
|---|---|---|
| Cluster | k3d in Docker, 1 server + 1 agent | k3s on Debian 13, single node |
| Bootstrap | [cluster/k3d-config.yaml](../cluster/k3d-config.yaml) | [k3s-config.yaml](k3s-config.yaml) + [bootstrap-host.sh](bootstrap-host.sh) |
| Root app | [root-app.yaml](../bootstrap/argocd/root-app.yaml) | [root-app-homelab.yaml](../bootstrap/argocd/root-app-homelab.yaml) |
| secure-ai-gateway | `gitops/` | cloud profile: `gitops/` + `gitops-homelab-cloud/` (provider APIs only, no in-cluster model) |
| Access | localhost | `kubectl` / `ssh` over the tailnet only |
| Juice Shop | deployed | not deployed (no vulnerable target on the home network) |
| runtime-security | Falco + Cilium L7 policies | Falco only (the L7 policies target juice-shop) |
| Hubble UI | on (`make hubble-ui`) | off ([cilium-values.yaml](cilium-values.yaml)); relay and metrics stay |

Same CNI (Cilium, flannel and the k3s netpol controller off), same Kyverno
guardrails, same default-deny namespaces. **ServiceLB and Traefik are
disabled**, so nothing is published on the home LAN by this repo, not even
through a NodePort; everything is reached with `kubectl port-forward` through
Tailscale.

## 1. Installer USB (on the Mac)

1. Download the Debian 13 netinst ISO:
   <https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/>
   (`debian-13.x.y-amd64-netinst.iso`) and check it against `SHA256SUMS` there:

   ```bash
   shasum -a 256 ~/Downloads/debian-13.*-amd64-netinst.iso
   ```

2. Write it to the stick with [balenaEtcher](https://etcher.balena.io/)
   (Flash from file → the stick → Flash). This erases the stick.

## 2. BIOS (first boot, monitor + keyboard once)

`Del` at power-on opens the BIOS, `F7` the boot menu.

| Setting | Value | Why |
|---|---|---|
| Power mode | Quiet (35 W) | quieter fan, ~same performance in reviews |
| Restore on AC power loss | Power On | comes back after a power cut |
| Wake-on-LAN | Enabled | can be woken remotely |
| UMA frame buffer | 1 GB (default 6 GB) | maximises host RAM (~30 GB); set 8 GB instead to hold Qwen 3.5 9B fully in VRAM (Vulkan, ~6 GB weights + KV cache, host keeps 24 GB) |
| Secure Boot | leave on | Debian's shim is signed |

## 3. Unattended Debian install

Boot the stick (`F7`, its **UEFI** entry) → **Advanced options → Automated install**. When asked
for the preseed location, enter:

```text
https://raw.githubusercontent.com/teodorio95-portofolio/secure-k8s-lab/homelab/homelab/preseed.cfg
```

[preseed.cfg](preseed.cfg) wipes the internal NVMe (factory Windows included),
installs SSH + standard tools only, no swap, the iGPU firmware and Vulkan
drivers. It only asks for the `teodorio95` password. Remove the stick when it
reboots.

**Installed by hand instead?** (guided install, "SSH server" + "standard system
utilities" only, root password left empty so the user gets sudo.) Then match
what the preseed would have done before step 4:

```bash
sudo hostnamectl set-hostname homelab   # charts pin PVs to this node name
sudo swapoff -a && sudo sed -i -E 's|^([^#].*[[:space:]]swap[[:space:]].*)$|# \1|' /etc/fstab
sudo apt-get install -y git rsync amd64-microcode firmware-amd-graphics firmware-realtek \
  mesa-vulkan-drivers vulkan-tools lm-sensors unattended-upgrades
```

If a desktop got installed, `sudo systemctl set-default multi-user.target`.

## 4. Host bootstrap (still at the console)

```bash
git clone -b homelab https://github.com/teodorio95-portofolio/secure-k8s-lab.git
sudo ./secure-k8s-lab/homelab/bootstrap-host.sh
```

It prints a Tailscale login URL: approve it from the Mac or iPhone. After that
the monitor and keyboard can go; everything else is remote.

## 5. Cluster bootstrap (from the Mac)

```bash
ssh teodorio95@homelab          # Tailscale SSH, no keys to manage
make homelab-kubeconfig         # -> ~/.kube/homelab.yaml (server: https://homelab:6443)
make homelab-up                 # Cilium + ArgoCD + root-app-homelab
export KUBECONFIG=~/.kube/homelab.yaml
make argocd-pass argocd-ui      # every existing target works with that KUBECONFIG
```

Then in `secure-ai-gateway` (branch `homelab`): `make sealing-key-install`
and, for the local-model profile only, `make homelab-images`. See its README
for cloud provider key setup.

⚠️ Before merging the cloud profile here, merge the gateway changes into
`secure-ai-gateway`'s `homelab` branch so it contains `gitops-homelab-cloud/`.
Switching an existing homelab to the cloud profile makes ArgoCD prune the
`ai-models` Application. Its resource finalizer deletes Ollama and its model PVC;
the model downloads again if you switch back to the local-model profile.

## Notes and next steps

- **Kubernetes version** is pinned to the lab's (`v1.30.4+k3s1`) so every chart
  and schema pin keeps matching; bump `K3S_VERSION` in `bootstrap-host.sh`
  together with `cluster/k3d-config.yaml`.
- **iGPU for models (local-model profile only)**: `apps/homelab/gpu-device-plugin.yaml` runs
  generic-device-plugin 0.2.0 (`homelab/gpu-device-plugin/`), which advertises
  the render node as `squat.ai/dri` (shareable by 4 pods). Ollama in
  `ai-models` requests it and runs Qwen 3.5 9B through Vulkan (Mesa RADV), with
  PSA `restricted` intact: no `hostPath`, no privileges. `bootstrap-host.sh`
  makes the render node 0666 so non-root pods can open it. Check after sync:

  ```bash
  kubectl get node homelab -o jsonpath='{.status.allocatable.squat\.ai/dri}'   # 4
  kubectl -n ai-models logs deploy/ollama | grep -iE 'vulkan|offload|inference compute'
  ```

  If the logs show `library=cpu`, the model runs on the CPU (still works,
  slower): check the BIOS UMA size and `vulkaninfo --summary` on the host.
- **UPS**: add `nut-client` and point it at the UPS over USB once it's bought.
