# Hey, I'm Daddy Apollo 👋

<p align="center">
  <img src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExMmF1MXdrZ2N2cmM5MXNxYWphYzgxeDNha3R5cHRtZGpvdnV1bWRlNiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/BGZTfUlsBmgaPLmKiN/giphy.gif" width="360" alt="Toji animated GIF" />
</p>

I'm based in **Montréal, Québec, Canada**, with a background in administration, finance, cooking, and computer-related projects. I enjoy technology, self-hosting, homelab infrastructure, virtualization, networking, and Linux—and learning by building, troubleshooting, and improving real systems.

<p align="center">
  <a href="https://docker.tailecf1e4.ts.net/">
    <img src="https://img.shields.io/badge/LinkStack-My%20links-5577aa?style=for-the-badge" alt="Visit my LinkStack page" />
  </a>
</p>

---

## 🖥️ My homelab journey

### First generation — HP ProDesk 600 G3 SFF *(retired)*

My first homelab was where I got hands-on with **Proxmox VE, TrueNAS, storage management, virtualization, AdGuard Home, Tailscale, Nginx Proxy Manager, Jellyfin**, and self-hosted media apps. This system is retired; visit [Homelab-Journey](https://github.com/eddycak37/Homelab-Journey) for the full story.

### Second generation — Lenovo ThinkPad T480 *(current host)*

| Component | Specification |
| --- | --- |
| Device | Lenovo ThinkPad T480 |
| CPU | Intel Core i5-8350U |
| Graphics | Intel UHD Graphics 620 |
| Memory | 16 GB DDR4-2400 |
| Storage | 2 TB NVMe SSD |
| Hypervisor | Proxmox VE |

I independently installed and configured **Proxmox VE, AdGuard Home, and LinkStack**. I later expanded the environment with ChatGPT assistance, building out Docker infrastructure and Compose stacks for media services, remote access, photo management, and troubleshooting.

### Current infrastructure

| Technology | Role |
| --- | --- |
| Proxmox VE | Virtualization and container management |
| AdGuard Home | DNS filtering and network DNS |
| Docker | Application deployment |
| Docker Compose | Container stack management |
| Tailscale | Secure remote connectivity |
| LinkStack | Personal link management |

Docker runs inside a **Debian 13 Proxmox LXC**. Docker containers run within that Debian environment; they are distinct from Proxmox LXC containers and virtual machines.

### Self-hosted applications

| Application | Purpose |
| --- | --- |
| Jellyfin | My self-hosted media server |
| Streamyfin | Jellyfin app on my iPad Air (5th generation) and iPhone 15 Pro |
| Finamp | Navidrome music app on my iPhone 15 Pro |
| Mealie | Recipe management |
| Immich | Photo and video management |
| Copyparty | File sharing and access |
| Seerr | Media request management |
| Radarr | Movie management |
| Sonarr | TV series management |
| Lidarr | Music management |
| Bazarr | Subtitle management |
| Prowlarr | Indexer management |
| qBittorrent | Torrent download client |
| SABnzbd | Usenet download client |
| Navidrome | Music streaming |
| MusicGrabber | Music playlist and acquisition workflow |
| FlareSolverr | Browser challenge assistance for compatible indexer requests |

Both Streamyfin clients use the same Jellyfin instance and libraries. On my iPad Air, I also use Mealie Recipes by Michael Haiszan. I installed Jellyfin on my Samsung Smart TV using Developer Mode and Apps2Samsung. Moonfin and Moonbase are present in my Jellyfin/Seerr environment; switching the iPad from Streamyfin to Moonfin is planned, not complete. For more, see [Homelab-Journey](https://github.com/eddycak37/Homelab-Journey), [Docker-Media-Server](https://github.com/eddycak37/Docker-Media-Server), and [Mealie](https://github.com/eddycak37/Mealie).

---

## 📂 Featured projects

Each guide explains what the technology does, how I used it in my homelab, and what I learned along the way. Start with the topic that interests you, then use the linked documentation to follow the details at your own pace.

| Repository | Description |
| --- | --- |
| [Homelab-Journey](https://github.com/eddycak37/Homelab-Journey) | Follow how I built and reshaped a home server, what a homelab can help you learn, and why I moved from an HP desktop to a ThinkPad. |
| [Proxmox-VE](https://github.com/eddycak37/Proxmox-VE) | Learn how I installed Proxmox VE on my ThinkPad and how a hypervisor lets one computer run separate virtual machines and Linux containers. |
| [Adguard-Home](https://github.com/eddycak37/Adguard-Home) | See how DNS filtering checks a device's website lookups against rules; I first set it up to reduce intrusive ads while reading manhua. |
| [Tailscale](https://github.com/eddycak37/Tailscale) | Learn how I set up private remote access to reach my homelab away from home, and what I discovered while comparing networking approaches. |
| [Docker-Media-Server](https://github.com/eddycak37/Docker-Media-Server) | Explore how I organize Docker applications, Compose stacks, storage, and networking for my current media and file services, with maintenance and recovery notes. |
| [LinkStack](https://docker.tailecf1e4.ts.net/) | Visit my personal link page, hosted as a separate guest in my homelab. |
| [Nextcloud](https://github.com/eddycak37/Nextcloud) | Read the story of my earlier self-hosted cloud: what I learned about file storage and reliability, and why I later moved file sharing to Copyparty. *(Not a current deployment.)* |

---

## 🛠️ Technologies & tools

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" width="42" height="42" alt="Linux" />
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/windows8/windows8-original.svg" width="42" height="42" alt="Windows" />
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-original.svg" width="42" height="42" alt="Android" />
  &nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apple/apple-original.svg" width="42" height="42" alt="Apple" />
  &nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/filezilla/BF0000" width="42" height="42" alt="FileZilla" />
</p>

---

## 🎮 Beyond technology

When I'm away from a project, I enjoy PC and console gaming, reading manhua, going to the gym, learning boxing and Muay Thai, and exploring new technologies through personal projects.

---

## ☕ Support my work

If you find my projects or documentation useful, you can support my work here:

<p align="center">
  <a href="https://www.buymeacoffee.com/eddycak37">
    <img src="https://logowik.com/content/uploads/images/buy-me-a-coffee7219.logowik.com.webp" height="40" alt="Buy Me a Coffee" />
  </a>
  &nbsp;&nbsp;
  <a href="https://ko-fi.com/H2H01SXZC7">
    <img src="https://ko-fi.com/img/githubbutton_sm.svg" height="40" alt="Ko-fi" />
  </a>
</p>

<p align="center"><em>Building, breaking, learning, and improving — one project at a time.</em></p>
