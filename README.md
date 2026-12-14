# Homelab | Self-Hosted Personal Infrastructure

**Project Status:** Active Development  
**Last Updated:** December 14, 2026

## 1\. Project Overview

My homelab is a personal infrastructure project focused on transforming repurposed HP and Acer laptops into a functional dual-node self-hosted infrastructure.

I started this project to develop practical experience in Linux administration, networking, containerization, storage management, cybersecurity, and self-hosted applications without purchasing dedicated server hardware.

Both servers use Debian. The HP handles storage and existing applications through CasaOS, while the Acer hosts infrastructure management and monitoring services. The infrastructure is designed to provide centralized file storage, file synchronization, remote access, multimedia streaming, photo management, and system monitoring.

This repository documents my development process, including hardware limitations, configurations, accomplishments, failures, troubleshooting, and future improvements.

## 2\. Project Objectives

* Repurpose existing computer hardware.
* Build an always-on personal server.
* Develop Linux system administration skills.
* Deploy and manage Docker containers.
* Establish private remote access.
* Centralize personal file storage.
* Synchronize files across multiple devices.
* Host personal multimedia applications.
* Reduce dependence on third-party cloud services.
* Develop backup and recovery procedures.
* Learn through experimentation and troubleshooting.

## 3\. Hardware Specifications

### Node 1: HP Storage Server

|Component|Specification|
|-|-|
|Computer|HP Stream 14-ds0xxx|
|Processor|AMD A4-9120e|
|Memory|4 GB RAM|
|Internal Storage|Approximately 62.5 GB|
|External Storage|Samsung T7 1 TB SSD|
|System Type|Repurposed laptop|
|Operating System|Debian Linux|
|Intended Operation|24/7 personal server|

### Node 2: Acer Compute and Management Server

|Component|Specification|
|-|-|
|Computer|Acer Aspire 5 A515-54 series|
|Processor|Intel Core i5-10210U, 4 cores / 8 threads|
|Memory|8 GB RAM|
|Internal Storage|256 GB NVMe SSD|
|Display|Damaged; repurposed for headless operation|
|Operating System|Debian 13.8|
|Intended Operation|Infrastructure management and monitoring|

### Hardware Selection

Rather than investing in expensive server equipment, I decided to repurpose a laptop that I already owned.

The limited processing power, memory, and internal storage presented challenges. However, these limitations provided an opportunity to learn how to manage system resources and build infrastructure using affordable hardware.

The Samsung T7 external SSD was introduced to expand the available storage capacity.

## 4\. Technology Stack

|Technology|Purpose|
|-|-|
|Debian|Base operating system|
|CasaOS|Server and application management|
|Docker|Containerized applications|
|SSH|Remote terminal administration|
|UFW|Firewall management|
|Tailscale|Private remote networking|
|Syncthing|File synchronization|
|Immich|Photo and video management|
|Jellyfin|Multimedia streaming|
|Navidrome|Music streaming|
|Glances|System resource monitoring|
|Homepage|Centralized service dashboard|

| Dockge | Docker Compose stack management |
| Cockpit | Linux administration |
| Beszel | Centralized hardware and container monitoring |
| Uptime Kuma | Service availability monitoring and status pages |
| Healthchecks.io | External heartbeat monitoring |
| Discord | Centralized notifications |
| SQLite | Uptime Kuma persistent database |
| cron | Scheduled heartbeat checks |
| smartmontools / nvme-cli | Storage health diagnostics |
| lm-sensors | Temperature monitoring |

## 5\. System Architecture

The following diagram represents the current logical architecture without private network or access details.

```mermaid
flowchart TD
    Clients\[Authorized client devices] --> VPN\[Private network]
    VPN --> HP\[HP storage node]
    VPN --> Acer\[Acer management node]
    HP --> Apps\[CasaOS / Immich / Syncthing / Glances]
    HP --> SSD\[External SSD]
    Acer --> Admin\[Dockge / Cockpit]
    Acer --> Beszel\[Beszel Hub]
    Acer --> Kuma\[Uptime Kuma]
    HP --> Beszel
    Acer --> Beszel
    Kuma --> Apps
    Kuma --> Admin
    Kuma --> Status\[Private status page]
    HP --> HC\[Healthchecks.io]
    Acer --> HC
    Beszel --> Alerts\[Discord notifications]
    Kuma --> Alerts
    HC --> Alerts
    HC --> Email\[Email integration]
```

The diagram describes logical relationships, not firewall rules or connection settings. Jellyfin, Navidrome and Homepage are historical or planned services rather than verified active workloads.

## 6\. Development History

### Phase 1: Repurposing the Laptop

The first stage involved identifying existing hardware that could be converted into a personal server.

I selected the HP Stream laptop as the foundation of the project. Although it was not designed for server workloads, it provided a starting point for experimenting with Linux and self-hosted infrastructure.

### Phase 2: Installing Debian

I installed a minimal Debian operating system to establish a lightweight server environment.

The objective was to reduce unnecessary resource consumption and provide a stable foundation for hosting applications.

### Phase 3: Configuring the Server

After installing Debian, I worked on configuring the system for continuous operation.

This included:

* Configuring SSH.
* Configuring the UFW firewall.
* Establishing stable local network addressing.
* Disabling sleep behavior when the laptop lid closes.
* Preparing the system for remote administration.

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

Tailscale was subsequently updated and private connectivity verified.

### Phase 7: File Synchronization

I configured Syncthing to synchronize files between devices.

The main synchronization folders were reported operational, establishing one of the core functions of the homelab.

### Phase 8: Multimedia Services

I expanded the homelab by installing or experimenting with applications for photo management, video streaming, and music streaming.

These applications included Immich, Jellyfin, and Navidrome.

### Phase 9: Monitoring and Dashboard

I introduced Glances and Homepage to improve system visibility and centralize access to hosted applications.

These tools are intended to make the server easier to monitor and administer.

### Phase 10: HP Maintenance and Synchronization Upgrades — December 11, 2026

I updated Debian packages, Docker and Tailscale on the original server and verified that the external SSD remained mounted and existing containers were running. I upgraded Syncthing to version 2.2.0 across the server and client computers. Before upgrading, I preserved configuration data and a rollback image for the server container. Existing synchronization folders and peer connections were retained. A dedicated end-to-end file transfer test was deferred.

I also resolved a DNS configuration conflict affecting Tailscale by retaining the host's existing DNS management. Private connectivity was verified after the change.

### Phase 11: Building a Second Server — December 14, 2026

I repurposed an Acer Aspire 5 with a damaged display. I installed Debian using a minimal installation environment and remote administration. The installer presented several problems: wireless authentication failures, interrupted remote sessions, unavailable utilities, DNS failures and incomplete user creation.

I restored wireless connectivity manually, corrected DNS resolution, completed package installation and created the missing administrative account. I configured persistent networking and lid-close behavior before attempting to boot the installed system.

The initial boot returned to firmware setup. I recovered using the installation media, mounted the installed filesystem and EFI partition, and entered the installed system through a chroot environment. EFI variables were initially unavailable because the required virtual filesystems were not mounted. After correcting the mounts, I inspected the UEFI boot entries and prioritized the Debian bootloader without disabling Secure Boot or reinstalling the operating system.

The Acer subsequently booted successfully and accepted remote connections. Firmware changed the boot order again, so I corrected it once more. A further controlled reboot remains deferred; persistent boot reliability is not yet proven.

### Phase 12: Hardware Diagnostics

|Test|HP|Acer|
|-|-|-|
|Storage SMART assessment|Internal and external drives passed|NVMe passed|
|Media errors|External SSD reported none|None reported|
|Short self-test|Internal test initiated; result unconfirmed|Completed without error|
|Kernel storage errors|None found in inspected boot logs|None found in inspected boot logs|
|Battery assessment|Runtime not tested|Approximately 83% of design charge capacity|

The Acer NVMe reported 8% estimated endurance consumed. The HP external SSD reported no media errors, although its unsafe shutdown counter warrants monitoring. These are point-in-time diagnostics, not guarantees against future failure.

### Phase 13: Infrastructure Management

I installed Docker Engine and Compose on the Acer, verified container execution, and established persistent directories for application data. Dockge was deployed for Compose management and Cockpit for Linux administration. Administrative interfaces were kept private. Automatic reboot behavior was disabled while boot reliability remained under investigation.

### Phase 14: Centralized Monitoring

I deployed Beszel Hub on the Acer and agents on both servers. The dashboard successfully displayed both systems, including CPU, memory, storage and temperature information. I resolved an initial agent connectivity problem and verified Discord test delivery.

I then deployed Uptime Kuma using SQLite and persistent container storage. Twelve service monitors were configured across both nodes, with two logical groups and a private status page. The HP application checks returned HTTP 200. An Acer SSH monitor initially failed because of container-to-host connectivity; changing Kuma to host networking resolved the observed failure. Cockpit monitoring initially rejected its self-signed certificate, so I configured a certificate exception for that individual monitor. All twelve monitors subsequently reported operational.

Finally, I configured four external Healthchecks.io heartbeats for both servers, Beszel Hub and Uptime Kuma. Scheduled checks run every minute with a two-minute grace period. Application heartbeats depend on successful HTTP responses rather than merely the presence of a scheduled job. All four checks were reported online. Discord test notifications worked for Beszel and Kuma; actual outage and recovery delivery and email delivery remain to be verified.

## 7\. Self-Hosted Applications

### CasaOS

CasaOS serves as the primary management interface for the homelab.

Its responsibilities include application deployment, container management, storage visibility, and centralized administration.

**Status:** Installed.

### Syncthing

Syncthing provides decentralized file synchronization between devices without requiring a traditional cloud storage provider.

**Status:** Upgraded to version 2.2.0; main folders reported up to date. Dedicated transfer testing pending.

### Immich

Immich is intended to provide a self-hosted alternative to cloud-based photo and video storage platforms.

**Objectives:**

* Centralized photo storage.
* Mobile photo uploads.
* Personal photo library management.
* External SSD integration.

**Status:** Running; HTTP availability verified. Complete storage and mobile upload validation pending.

### Jellyfin

Jellyfin provides a self-hosted multimedia streaming platform.

**Objectives:**

* Host personal video files.
* Organize multimedia libraries.
* Stream content across devices.
* Evaluate playback performance on limited hardware.

**Status:** Historical deployment recorded; not present in the latest running-container inventory.

### Navidrome

Navidrome provides a self-hosted music streaming platform.

**Objectives:**

* Centralize personal music files.
* Organize music libraries.
* Stream music across compatible devices.

**Status:** Historical deployment recorded; not present in the latest running-container inventory.

### Tailscale

Tailscale is used as part of the private remote networking infrastructure.

**Status:** Host installation and private connectivity verified on both servers.

### Glances

Glances provides visibility into system resources, including processor usage, memory consumption, storage utilization, and running processes.

**Status:** Running; HTTP availability verified.

### Homepage

Homepage is intended to provide a centralized dashboard for accessing the different services hosted on the server.

**Status:** Historical deployment recorded; centralized dashboard rebuild planned.

### Dockge and Cockpit

**Status:** Operational on the Acer. Private management interfaces and persistent application configuration established.

### Beszel

**Status:** Both nodes reporting hardware metrics. Discord test notification delivered.

### Uptime Kuma

**Status:** Twelve service monitors operational at the latest check. Two groups and a private status page created. Discord test notification delivered.

### Healthchecks.io

**Status:** Four external heartbeat checks online. Email and Discord integrations assigned; actual outage and recovery testing pending.

## 8\. Failures and Technical Challenges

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

* Filesystem identification.
* Device UUID identification.
* Mount point configuration.
* Persistent mounting through `/etc/fstab`.
* Storage permissions.

**Lesson Learned**

Connecting a storage device is not the same as correctly integrating it into server infrastructure.

**Status:** Mount verified during maintenance; controlled reboot verification pending.

### 8.5 Docker Volume Mapping

**Challenge**

Docker applications require correct volume mappings to access files stored outside their containers.

Incorrect mappings can prevent applications from discovering media files or cause application data to be stored in unintended locations.

**Troubleshooting Areas**

* Host directory paths.
* Container directory paths.
* Read and write permissions.
* External SSD accessibility.
* Persistent application data.

**Lesson Learned**

Understanding the relationship between host storage and container storage is essential when deploying self-hosted applications.

**Status:** Syncthing mappings inspected and preserved during upgrade; broader audit pending.

### 8.6 CasaOS Network Accessibility

**Challenge**

Accessing the CasaOS dashboard depends on network connectivity, hostname resolution, the server's IP address, and service availability.

**Troubleshooting Areas**

* Local IP address identification.
* Hostname resolution.
* Firewall configuration.
* CasaOS service status.
* Local network connectivity.

**Lesson Learned**

Application accessibility depends on multiple layers of infrastructure, not only whether the application is installed.

**Status:** HTTP connectivity verified.

### 8.7 Tailscale Configuration

**Challenge**

Remote networking requires an understanding of how Tailscale interacts with the host operating system and containerized applications.

**Troubleshooting Areas**

* Host versus container deployment.
* Device authentication.
* Private network connectivity.
* Application accessibility.
* Remote access permissions.

**Lesson Learned**

Secure remote access should be planned as part of the infrastructure rather than added without considering network architecture.

**Status:** Private connectivity verified; broader access-policy review pending.

### 8.8 Immich Storage Integration

**Challenge**

A photo management platform requires reliable storage configuration to prevent uploaded photographs from being stored in unintended locations.

**Troubleshooting Areas**

* External storage integration.
* Upload directories.
* Container permissions.
* Mobile application connectivity.
* Photo retrieval.

**Lesson Learned**

Successful application deployment does not automatically confirm that user data is being stored correctly.

**Status:** Complete upload and retrieval testing pending.

### 8.9 Jellyfin Media Libraries

**Challenge**

Jellyfin requires access to correctly configured media directories.

The limited processing power of the server may also affect multimedia transcoding.

**Troubleshooting Areas**

* Media directory mappings.
* File permissions.
* Library scanning.
* Direct playback.
* Processor utilization.

**Lesson Learned**

Media server performance depends on hardware capabilities, file formats, and client compatibility.

**Status:** Playback and performance testing pending.

### 8.10 Navidrome Music Directory

**Challenge**

Navidrome requires access to the correct music directory before it can discover and organize music files.

**Troubleshooting Areas**

* Music folder location.
* Docker volume mappings.
* Directory permissions.
* Library scanning.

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

* Docker restart policies.
* Storage mount availability.
* Application dependencies.
* Service startup behavior.

**Lesson Learned**

A reliable server must recover from interruptions without requiring extensive manual intervention.

**Status:** Controlled reboot testing pending.

### 8.13–8.21 Additional Failures and Resolutions

|Challenge|Investigation and resolution|Lesson learned|
|-|-|-|
|Installer wireless authentication failure|Restored wireless connectivity manually after conflicting network processes interrupted remote installation.|Validate connectivity before relying on remote administration.|
|Missing installer utilities|Adapted troubleshooting to the limited installation shell.|Recovery environments differ from full Linux installations.|
|Package mirror failure|Restored routing and DNS resolution; retried package installation.|Separate DNS failures from package repository failures.|
|Missing administrative account|Created the account and verified administrative permissions before boot.|Validate user creation before leaving an installer.|
|UEFI boot failure|Mounted the installed system and EFI variables, inspected boot entries and corrected boot priority.|Verify firmware state as well as installed boot files.|
|Tailscale DNS conflict|Retained host DNS management and verified connectivity.|Avoid competing network configuration managers.|
|Beszel agent connectivity|Tested reachability and confirmed both agents reporting; exact initial root cause not established.|Test from the monitoring environment itself.|
|Kuma SSH monitor false outage|Changed container networking and verified recovery.|Container-to-host connectivity differs from external client connectivity.|
|Cockpit certificate rejection|Applied a monitor-specific TLS verification exception.|Distinguish certificate trust failures from application downtime.|

## 9\. Failure Tracking

|ID|Technical Challenge|Status|
|-|-|-|
|HL-001|Limited internal storage|External SSD added|
|HL-002|Limited CPU and RAM|Ongoing limitation|
|HL-003|Laptop sleep behavior|Configuration completed|
|HL-004|Persistent SSD mounting|Verification pending|
|HL-005|Docker volume mappings|Verification pending|
|HL-006|CasaOS accessibility|Verified|
|HL-007|Tailscale connectivity|Verified|
|HL-008|Immich storage integration|Testing pending|
|HL-009|Jellyfin media libraries|Testing pending|
|HL-010|Navidrome music directory|Testing pending|
|HL-011|Homepage configuration|Verification pending|
|HL-012|Container recovery|Testing pending|
|HL-013|Installer wireless failure|Resolved|
|HL-014|Missing installer utilities|Worked around|
|HL-015|DNS and package mirror failure|Resolved|
|HL-016|Missing administrative account|Resolved|
|HL-017|UEFI boot failure|Recovered; repeat reboot pending|
|HL-018|Tailscale DNS conflict|Resolved|
|HL-019|Beszel agent connectivity|Recovered; exact cause unconfirmed|
|HL-020|Kuma container-to-host connectivity|Resolved|
|HL-021|Cockpit certificate rejection|Resolved for monitoring|

Future failures will be documented with sanitized error messages, attempted solutions, root causes, and final resolutions when available.

## 10\. Linux Administration and Commands

The following generic diagnostic commands illustrate the administration techniques used during development. Private connection commands, actual network settings, account details and raw diagnostic output are intentionally omitted.

```bash
lscpu
free -h
uptime
df -h
lsblk
docker ps
docker stats
docker system df
systemctl --failed
journalctl -p err -b
```

I also used service logs, container inspection, storage diagnostics, package management, EFI boot inspection and scheduled jobs to investigate and resolve infrastructure problems. Actual outputs are kept private because they may contain sensitive identifiers.

## 11\. Security

Security is an important consideration when hosting personal applications and storing private information.

The recorded infrastructure includes SSH, UFW, and Tailscale.

Additional security objectives include:

* Restricting unnecessary network exposure.
* Maintaining operating system updates.
* Reviewing firewall rules.
* Protecting application credentials.
* Reviewing SSH authentication settings.
* Limiting administrative access.
* Maintaining secure backups.
* Avoiding unnecessary public port forwarding.

Sensitive information will not be included in this public repository.

This includes passwords, API keys, authentication tokens, private keys, personal files, and unredacted network information.

The management interfaces are intentionally private. Host networking was selected for Kuma to enable local service checks, with reduced network isolation as a trade-off. The Cockpit certificate exception is limited to its monitor. A full security audit remains pending.

## 12\. Testing and Validation

|Test|Result|
|-|-|
|Debian installation|Completed historically|
|CasaOS installation|Completed historically|
|SSH configuration|Completed historically|
|Firewall configuration|Completed historically|
|Local network addressing|Configured historically|
|Lid-close sleep configuration|Completed historically|
|External SSD connection|Completed historically|
|Syncthing synchronization|Main folders reported operational|
|Persistent storage after reboot|Pending|
|Docker volume validation|Pending|
|Remote network connectivity|Verified on both nodes|
|Immich mobile uploads|Pending|
|Jellyfin playback|Pending|
|Navidrome playback|Pending|
|Homepage service links|Pending|
|Automatic service recovery|Pending|
|Backup restoration|Pending|
|Acer Debian boot|Successful after recovery; repeat reboot pending|
|Storage SMART assessment|Passed on inspected drives|
|Beszel agents|Both nodes reporting|
|Uptime Kuma service checks|12 operational at latest observation|
|External heartbeats|4 online|
|Discord test messages|Beszel and Kuma confirmed|
|Actual outage and recovery alerts|Pending|
|Email delivery|Pending|
|Private status page|Created and operational|

## 13\. Skills Developed

Through this project, I have gained practical experience working with:

* Linux operating systems.
* Command-line administration.
* Server configuration.
* Computer hardware repurposing.
* Docker containerization.
* Self-hosted applications.
* Network configuration.
* Remote administration.
* Firewall management.
* Storage management.
* Technical troubleshooting.
* System monitoring.
* Infrastructure planning.
* Technical documentation.

## 14\. Future Improvements

### Infrastructure

* \[x] Add a more capable second server.
* \[ ] Increase available system memory.
* \[ ] Establish reliable persistent storage.
* \[ ] Document application configurations.
* \[ ] Optimize system resource consumption.
* \[ ] Verify automatic application recovery.

### Networking and Security

* \[x] Verify private connectivity to both servers.
* \[ ] Review firewall rules.
* \[ ] Review SSH authentication.
* \[x] Establish hardware, application and external heartbeat monitoring.
* \[ ] Verify actual outage and recovery notifications.
* \[ ] Evaluate network segmentation.

### Applications

* \[ ] Complete Immich storage configuration.
* \[ ] Validate mobile photo uploads.
* \[ ] Complete Jellyfin library configuration.
* \[ ] Complete Navidrome library configuration.
* \[ ] Build the centralized Homepage application launcher.
* \[ ] Evaluate additional self-hosted applications.

### Backup and Recovery

* \[ ] Establish automated backups.
* \[ ] Back up application configurations.
* \[ ] Back up important personal files.
* \[ ] Test data restoration.
* \[ ] Document disaster recovery procedures.
* \[ ] Implement battery-aware shutdown and test power recovery.

### Performance

* \[x] Record initial resource usage and storage health.
* \[ ] Benchmark sustained resource consumption.
* \[ ] Measure processor utilization.
* \[ ] Measure storage performance.
* \[ ] Evaluate multimedia streaming performance.
* \[ ] Evaluate power consumption.
* \[ ] Identify resource-intensive containers.

## 15.Lessons Learned

This project has demonstrated that building a homelab involves much more than installing applications.

A functional server requires coordination between hardware, operating systems, networking, storage, security, and application configurations.

Working with limited hardware has encouraged me to consider resource efficiency and infrastructure planning rather than relying exclusively on more powerful equipment.

I have also learned the importance of documenting configurations, validating application functionality, understanding storage dependencies, and preparing for system failures.

The technical challenges encountered throughout this project are valuable because they provide opportunities to understand how different components interact and how infrastructure problems can be identified and resolved.

## 16\. Current Project Status

The homelab remains under active development. As of December 14, 2026, both Debian servers are operational, with twelve service monitors, four external heartbeats, and three complementary monitoring platforms. The HP continues to host storage and existing applications, while the Acer provides management and monitoring services.

The next development priorities are the Homepage application launcher, independent automated backups, battery and power management, security review, actual notification testing and controlled reboot verification. Synchronization is not a substitute for independent backups. HTTP availability does not prove every application function is working, and the external Kuma heartbeat verifies web responsiveness rather than every internal monitor.

## 17\. Conclusion

My homelab represents an ongoing effort to develop practical technical experience through hands-on experimentation.

By repurposing existing hardware, I have created a personal environment for exploring Linux administration, networking, containerization, self-hosted services, and infrastructure management.

The project is not intended to represent a finished enterprise-grade server. Instead, it serves as a continuously evolving learning platform where I can experiment with technologies, encounter technical challenges, improve my troubleshooting abilities, and develop more reliable infrastructure.

Every successful configuration, unsuccessful attempt, and technical discovery contributes to my understanding of computer systems and infrastructure development.

\---

**Personal Homelab Infrastructure Project**

