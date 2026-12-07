# Homelab | Self-Hosted Personal Server

**Author:** Fritznel Serdon  
**Project Status:** Active Development  
**Last Updated:** December 7, 2026

## 1. Project Overview

My homelab is a personal infrastructure project focused on transforming a repurposed HP Stream laptop into a functional self-hosted server.

I started this project to develop practical experience in Linux administration, networking, containerization, storage management, cybersecurity, and self-hosted applications without purchasing dedicated server hardware.

The project uses Debian as its operating system and CasaOS as its application management interface. The server is designed to provide centralized file storage, file synchronization, remote access, multimedia streaming, photo management, and system monitoring.

This repository documents my development process, including hardware limitations, configurations, accomplishments, failures, troubleshooting, and future improvements.

## 2. Project Objectives

- Repurpose existing computer hardware.
- Build an always-on personal server.
- Develop Linux system administration skills.
- Deploy and manage Docker containers.
- Establish private remote access.
- Centralize personal file storage.
- Synchronize files across multiple devices.
- Host personal multimedia applications.
- Reduce dependence on third-party cloud services.
- Develop backup and recovery procedures.
- Learn through experimentation and troubleshooting.

## 3. Hardware Specifications

| Component | Specification |
|---|---|
| Computer | HP Stream 14-ds0xxx |
| Processor | AMD A4-9120e |
| Memory | 4 GB RAM |
| Internal Storage | Approximately 62.5 GB |
| External Storage | Samsung T7 1 TB SSD |
| System Type | Repurposed laptop |
| Operating System | Debian Linux |
| Intended Operation | 24/7 personal server |

### Hardware Selection

Rather than investing in expensive server equipment, I decided to repurpose a laptop that I already owned.

The limited processing power, memory, and internal storage presented challenges. However, these limitations provided an opportunity to learn how to manage system resources and build infrastructure using affordable hardware.

The Samsung T7 external SSD was introduced to expand the available storage capacity.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Debian | Base operating system |
| CasaOS | Server and application management |
| Docker | Containerized applications |
| SSH | Remote terminal administration |
| UFW | Firewall management |
| Tailscale | Private remote networking |
| Syncthing | File synchronization |
| Immich | Photo and video management |
| Jellyfin | Multimedia streaming |
| Navidrome | Music streaming |
| Glances | System resource monitoring |
| Homepage | Centralized service dashboard |

## 5. System Architecture

The following diagram represents the intended logical architecture of the homelab.

```mermaid
flowchart TD
    A[Local Devices] --> B[Home Network]
    C[Remote Devices] --> D[Tailscale]
    B --> E[HP Stream Server]
    D --> E
    E --> F[Debian Linux]
    F --> G[CasaOS]
    G --> H[Docker]
    H --> I[Syncthing]
    H --> J[Immich]
    H --> K[Jellyfin]
    H --> L[Navidrome]
    H --> M[Glances]
    H --> N[Homepage]
    H -. Storage mappings .-> O[Samsung T7 1TB SSD]
```

## 6. Development History

### Phase 1: Repurposing the Laptop

The first stage involved identifying existing hardware that could be converted into a personal server.

I selected the HP Stream laptop as the foundation of the project. Although it was not designed for server workloads, it provided a starting point for experimenting with Linux and self-hosted infrastructure.

### Phase 2: Installing Debian

I installed a minimal Debian operating system to establish a lightweight server environment.

The objective was to reduce unnecessary resource consumption and provide a stable foundation for hosting applications.

### Phase 3: Configuring the Server

After installing Debian, I worked on configuring the system for continuous operation.

This included:

- Configuring SSH.
- Configuring the UFW firewall.
- Establishing stable local network addressing.
- Disabling sleep behavior when the laptop lid closes.
- Preparing the system for remote administration.

These configurations allowed the laptop to transition from a conventional personal computer toward a dedicated server.

### Phase 4: Installing CasaOS

I installed CasaOS to simplify application deployment and server management.

CasaOS provided a graphical interface that allowed me to manage applications, access system information, and work with Docker containers.

By October 10, 2026, I was working with the CasaOS dashboard and its local network accessibility.

### Phase 5: Expanding Storage

The laptop's internal storage was insufficient for the intended multimedia and file storage workloads.

To address this limitation, I introduced a Samsung T7 1 TB external SSD.

This stage introduced additional technical considerations involving Linux filesystems, mounting storage devices, persistent mounts, permissions, and Docker volume mappings.

### Phase 6: Remote Access

I worked with Tailscale to establish private access to the server from devices outside my local network.

The objective was to access my infrastructure without unnecessarily exposing application ports to the public internet.

A previously recorded Tailscale version was 1.98.4.

### Phase 7: File Synchronization

I configured Syncthing to synchronize files between devices.

The main synchronization folders were reported operational, establishing one of the core functions of the homelab.

### Phase 8: Multimedia Services

I expanded the homelab by installing or experimenting with applications for photo management, video streaming, and music streaming.

These applications included Immich, Jellyfin, and Navidrome.

### Phase 9: Monitoring and Dashboard

I introduced Glances and Homepage to improve system visibility and centralize access to hosted applications.

These tools are intended to make the server easier to monitor and administer.

## 7. Self-Hosted Applications

### CasaOS

CasaOS serves as the primary management interface for the homelab.

Its responsibilities include application deployment, container management, storage visibility, and centralized administration.

**Status:** Installed.

### Syncthing

Syncthing provides decentralized file synchronization between devices without requiring a traditional cloud storage provider.

**Status:** Main synchronization folders reported operational.

### Immich

Immich is intended to provide a self-hosted alternative to cloud-based photo and video storage platforms.

**Objectives:**

- Centralized photo storage.
- Mobile photo uploads.
- Personal photo library management.
- External SSD integration.

**Status:** Deployment recorded. Complete storage and mobile upload validation pending.

### Jellyfin

Jellyfin provides a self-hosted multimedia streaming platform.

**Objectives:**

- Host personal video files.
- Organize multimedia libraries.
- Stream content across devices.
- Evaluate playback performance on limited hardware.

**Status:** Deployment recorded. Media libraries and playback require validation.

### Navidrome

Navidrome provides a self-hosted music streaming platform.

**Objectives:**

- Centralize personal music files.
- Organize music libraries.
- Stream music across compatible devices.

**Status:** Deployment recorded. Music directory and playback require validation.

### Tailscale

Tailscale is used as part of the private remote networking infrastructure.

**Status:** Configuration recorded. Remote connectivity and deployment method require verification.

### Glances

Glances provides visibility into system resources, including processor usage, memory consumption, storage utilization, and running processes.

**Status:** Deployment recorded.

### Homepage

Homepage is intended to provide a centralized dashboard for accessing the different services hosted on the server.

**Status:** Deployment recorded. Service links require verification.

## 8. Failures and Technical Challenges

One of the most important aspects of this project is documenting the challenges encountered throughout development.

The homelab was not built through a single successful installation. Its development involves experimentation, configuration changes, troubleshooting, and identifying the limitations of the available hardware.

The following sections distinguish established hardware limitations from configuration issues that still require testing.

### 8.1 Limited Internal Storage

**Problem**

The laptop contains approximately 62.5 GB of internal storage.

This limits the amount of application data, Docker images, multimedia files, and system logs that can be stored internally.

**Approach**

I introduced a Samsung T7 1 TB external SSD to expand storage capacity.

**Lesson Learned**

Storage planning is an important part of server deployment. Application data and personal files should be separated from limited operating system storage where practical.

**Status:** Hardware limitation addressed through additional storage. Application storage mappings require verification.

### 8.2 Limited Processing Power and Memory

**Problem**

The AMD A4-9120e processor and 4 GB of RAM limit the workloads that the server can support simultaneously.

Applications involving multimedia transcoding, photo indexing, and background processing may place significant demands on the system.

**Approach**

Use a lightweight operating system and evaluate the resource requirements of individual applications.

**Lesson Learned**

Installing multiple services does not guarantee that the hardware can operate all of them efficiently.

**Status:** Performance benchmarking pending.

### 8.3 Laptop Sleep Behavior

**Problem**

A conventional laptop may enter sleep mode when its lid is closed.

This behavior is unsuitable for an always-on server because it can interrupt application availability and network access.

**Solution**

I configured the system to prevent lid-close sleep behavior.

**Lesson Learned**

Repurposed consumer hardware requires additional operating system configuration before it can function reliably as server infrastructure.

**Status:** Configuration completed. Reboot validation pending.

### 8.4 External SSD Mounting

**Challenge**

External storage must remain accessible after system restarts.

If the drive is not mounted correctly, applications may lose access to their data or write files to internal storage instead.

**Troubleshooting Areas**

- Filesystem identification.
- Device UUID identification.
- Mount point configuration.
- Persistent mounting through `/etc/fstab`.
- Storage permissions.

**Lesson Learned**

Connecting a storage device is not the same as correctly integrating it into server infrastructure.

**Status:** Persistent mounting requires verification.

### 8.5 Docker Volume Mapping

**Challenge**

Docker applications require correct volume mappings to access files stored outside their containers.

Incorrect mappings can prevent applications from discovering media files or cause application data to be stored in unintended locations.

**Troubleshooting Areas**

- Host directory paths.
- Container directory paths.
- Read and write permissions.
- External SSD accessibility.
- Persistent application data.

**Lesson Learned**

Understanding the relationship between host storage and container storage is essential when deploying self-hosted applications.

**Status:** Configuration audit pending.

### 8.6 CasaOS Network Accessibility

**Challenge**

Accessing the CasaOS dashboard depends on network connectivity, hostname resolution, the server's IP address, and service availability.

**Troubleshooting Areas**

- Local IP address identification.
- Hostname resolution.
- Firewall configuration.
- CasaOS service status.
- Local network connectivity.

**Lesson Learned**

Application accessibility depends on multiple layers of infrastructure, not only whether the application is installed.

**Status:** Current connectivity requires verification.

### 8.7 Tailscale Configuration

**Challenge**

Remote networking requires an understanding of how Tailscale interacts with the host operating system and containerized applications.

**Troubleshooting Areas**

- Host versus container deployment.
- Device authentication.
- Private network connectivity.
- Application accessibility.
- Remote access permissions.

**Lesson Learned**

Secure remote access should be planned as part of the infrastructure rather than added without considering network architecture.

**Status:** End-to-end remote connectivity requires verification.

### 8.8 Immich Storage Integration

**Challenge**

A photo management platform requires reliable storage configuration to prevent uploaded photographs from being stored in unintended locations.

**Troubleshooting Areas**

- External storage integration.
- Upload directories.
- Container permissions.
- Mobile application connectivity.
- Photo retrieval.

**Lesson Learned**

Successful application deployment does not automatically confirm that user data is being stored correctly.

**Status:** Complete upload and retrieval testing pending.

### 8.9 Jellyfin Media Libraries

**Challenge**

Jellyfin requires access to correctly configured media directories.

The limited processing power of the server may also affect multimedia transcoding.

**Troubleshooting Areas**

- Media directory mappings.
- File permissions.
- Library scanning.
- Direct playback.
- Processor utilization.

**Lesson Learned**

Media server performance depends on hardware capabilities, file formats, and client compatibility.

**Status:** Playback and performance testing pending.

### 8.10 Navidrome Music Directory

**Challenge**

Navidrome requires access to the correct music directory before it can discover and organize music files.

**Troubleshooting Areas**

- Music folder location.
- Docker volume mappings.
- Directory permissions.
- Library scanning.

**Lesson Learned**

Consistent storage organization simplifies the deployment of multiple multimedia applications.

**Status:** Music discovery and playback require validation.

### 8.11 Homepage Dashboard Configuration

**Challenge**

A centralized dashboard requires accurate service addresses and application ports.

Incorrect configuration can result in links that do not connect to the intended applications.

**Lesson Learned**

Documentation of application addresses and service configurations is important when managing multiple self-hosted services.

**Status:** Dashboard link verification pending.

### 8.12 Container Recovery After Restart

**Challenge**

Applications must recover correctly following a server restart or unexpected shutdown.

Applications that depend on external storage must also start after their required storage becomes available.

**Troubleshooting Areas**

- Docker restart policies.
- Storage mount availability.
- Application dependencies.
- Service startup behavior.

**Lesson Learned**

A reliable server must recover from interruptions without requiring extensive manual intervention.

**Status:** Controlled reboot testing pending.

## 9. Failure Tracking

| ID | Technical Challenge | Status |
|---|---|---|
| HL-001 | Limited internal storage | External SSD added |
| HL-002 | Limited CPU and RAM | Ongoing limitation |
| HL-003 | Laptop sleep behavior | Configuration completed |
| HL-004 | Persistent SSD mounting | Verification pending |
| HL-005 | Docker volume mappings | Verification pending |
| HL-006 | CasaOS accessibility | Verification pending |
| HL-007 | Tailscale connectivity | Verification pending |
| HL-008 | Immich storage integration | Testing pending |
| HL-009 | Jellyfin media libraries | Testing pending |
| HL-010 | Navidrome music directory | Testing pending |
| HL-011 | Homepage configuration | Verification pending |
| HL-012 | Container recovery | Testing pending |

Future failures will be documented with their exact error messages, attempted solutions, root causes, and final resolutions when available.

## 10. Linux Administration and Commands

The following commands serve as a reference for administering and troubleshooting the homelab. They are not an exact transcript of every command executed during development.

### System Information

```bash
hostnamectl
uname -a
lscpu
free -h
uptime
```

### Network Information

```bash
hostname -I
ip addr
ip route
```

### Storage Management

```bash
lsblk
lsblk -f
df -h
findmnt
cat /etc/fstab
```

### Docker Management

Display running containers:

```bash
docker ps
```

Display all containers:

```bash
docker ps -a
```

Monitor container resource usage:

```bash
docker stats
```

Inspect Docker storage consumption:

```bash
docker system df
```

View application logs:

```bash
docker logs --tail 100 <container-name>
```

Inspect container configurations:

```bash
docker inspect <container-name>
```

Inspect container storage mappings:

```bash
docker inspect <container-name> --format '{{json .Mounts}}'
```

### Firewall Management

```bash
sudo ufw status verbose
```

### CasaOS Service Management

```bash
systemctl status casaos
```

### Tailscale Diagnostics

If Tailscale is installed directly on the host:

```bash
tailscale status
tailscale ip -4
```

### System Logs

```bash
journalctl -p err -b
```

These commands provide visibility into the operating system, network, storage devices, application containers, and system errors.

## 11. Security

Security is an important consideration when hosting personal applications and storing private information.

The recorded infrastructure includes SSH, UFW, and Tailscale.

Additional security objectives include:

- Restricting unnecessary network exposure.
- Maintaining operating system updates.
- Reviewing firewall rules.
- Protecting application credentials.
- Reviewing SSH authentication settings.
- Limiting administrative access.
- Maintaining secure backups.
- Avoiding unnecessary public port forwarding.

Sensitive information will not be included in this public repository.

This includes passwords, API keys, authentication tokens, private keys, personal files, and unredacted network information.

## 12. Testing and Validation

| Test | Result |
|---|---|
| Debian installation | Completed historically |
| CasaOS installation | Completed historically |
| SSH configuration | Completed historically |
| Firewall configuration | Completed historically |
| Local network addressing | Configured historically |
| Lid-close sleep configuration | Completed historically |
| External SSD connection | Completed historically |
| Syncthing synchronization | Main folders reported operational |
| Persistent storage after reboot | Pending |
| Docker volume validation | Pending |
| Remote network connectivity | Pending verification |
| Immich mobile uploads | Pending |
| Jellyfin playback | Pending |
| Navidrome playback | Pending |
| Homepage service links | Pending |
| Automatic service recovery | Pending |
| Backup restoration | Pending |

## 13. Skills Developed

Through this project, I have gained practical experience working with:

- Linux operating systems.
- Command-line administration.
- Server configuration.
- Computer hardware repurposing.
- Docker containerization.
- Self-hosted applications.
- Network configuration.
- Remote administration.
- Firewall management.
- Storage management.
- Technical troubleshooting.
- System monitoring.
- Infrastructure planning.
- Technical documentation.

## 14. Future Improvements

### Infrastructure

- [ ] Upgrade to more capable server hardware.
- [ ] Increase available system memory.
- [ ] Establish reliable persistent storage.
- [ ] Document application configurations.
- [ ] Optimize system resource consumption.
- [ ] Verify automatic application recovery.

### Networking and Security

- [ ] Complete Tailscale connectivity testing.
- [ ] Review firewall rules.
- [ ] Review SSH authentication.
- [ ] Establish network monitoring.
- [ ] Evaluate network segmentation.

### Applications

- [ ] Complete Immich storage configuration.
- [ ] Validate mobile photo uploads.
- [ ] Complete Jellyfin library configuration.
- [ ] Complete Navidrome library configuration.
- [ ] Finalize the Homepage dashboard.
- [ ] Evaluate additional self-hosted applications.

### Backup and Recovery

- [ ] Establish automated backups.
- [ ] Back up application configurations.
- [ ] Back up important personal files.
- [ ] Test data restoration.
- [ ] Document disaster recovery procedures.

### Performance

- [ ] Measure idle memory consumption.
- [ ] Measure processor utilization.
- [ ] Measure storage performance.
- [ ] Evaluate multimedia streaming performance.
- [ ] Evaluate power consumption.
- [ ] Identify resource-intensive containers.

## 15. Project Gallery

Photographs and screenshots will be added directly to this README as the project develops.

Planned documentation includes:

- Original HP Stream laptop.
- Physical server setup.
- Samsung T7 external SSD.
- Debian terminal.
- CasaOS dashboard.
- Docker containers.
- Syncthing interface.
- Immich interface.
- Jellyfin interface.
- Navidrome interface.
- Glances monitoring dashboard.
- Homepage dashboard.
- Troubleshooting screenshots.

## 16. Lessons Learned

This project has demonstrated that building a homelab involves much more than installing applications.

A functional server requires coordination between hardware, operating systems, networking, storage, security, and application configurations.

Working with limited hardware has encouraged me to consider resource efficiency and infrastructure planning rather than relying exclusively on more powerful equipment.

I have also learned the importance of documenting configurations, validating application functionality, understanding storage dependencies, and preparing for system failures.

The technical challenges encountered throughout this project are valuable because they provide opportunities to understand how different components interact and how infrastructure problems can be identified and resolved.

## 17. Current Project Status

The homelab remains under active development.

The base operating system, application management environment, external storage, remote administration configurations, and file synchronization functionality have been established historically.

Additional work is required to verify application configurations, improve storage reliability, establish backup procedures, evaluate performance, and validate recovery following system interruptions.

## 18. Conclusion

My homelab represents an ongoing effort to develop practical technical experience through hands-on experimentation.

By repurposing existing hardware, I have created a personal environment for exploring Linux administration, networking, containerization, self-hosted services, and infrastructure management.

The project is not intended to represent a finished enterprise-grade server. Instead, it serves as a continuously evolving learning platform where I can experiment with technologies, encounter technical challenges, improve my troubleshooting abilities, and develop more reliable infrastructure.

Every successful configuration, unsuccessful attempt, and technical discovery contributes to my understanding of computer systems and infrastructure development.

---

**Developed and maintained by Fritznel Serdon**

*This repository will continue to evolve as new services, configurations, technical challenges, and improvements are introduced.*
