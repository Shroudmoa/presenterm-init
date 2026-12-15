
---
title: "BEYOND THE TERMINAL"
sub_title: "A visual journey through modern infrastructure"
author: "Technical Showcase"
---

<!-- no_footer -->

![image:width:100%](assets/cover.jpg)

<!-- end_slide -->

<!-- jump_to_middle -->

# THE DIGITAL WORLD

**Everything is connected.**

From bare metal to the cloud.

<!-- pause -->

> Infrastructure is not just hardware.
> It is the foundation of everything we build.

<!-- end_slide -->

## THE DATA CENTER

<!-- column_layout: [3, 2] -->

<!-- column: 0 -->

### The physical layer

Modern infrastructure depends on:

- Compute
- Storage
- Networking
- Power and cooling
- Redundancy

<!-- pause -->

**The challenge**

Keeping everything available, scalable and secure.

<!-- column: 1 -->

![image:width:100%](assets/datacenter.jpg)

*Modern data center infrastructure*

<!-- reset_layout -->

<!-- end_slide -->

## PETS VS. CATTLE

Two different infrastructure philosophies.

<!-- column_layout: [1, 1] -->

<!-- column: 0 -->

### PET SERVERS

![image:width:100%](assets/server-rack.jpg)

<span style="color: #f0ad4e">Unique and individually maintained.</span>

- Manually configured
- Special identities
- Carefully maintained
- Difficult to replace

<!-- column: 1 -->

### CATTLE SERVERS

![image:width:100%](assets/cloud.jpg)

<span style="color: #55d6a5">Standardized and replaceable.</span>

- Automated provisioning
- Identical configurations
- Easily replaced
- Infrastructure as Code

<!-- reset_layout -->

<!-- pause -->

**Modern cloud infrastructure generally favors Cattle.**

<!-- end_slide -->

## HOW A REQUEST TRAVELS

A simplified web application architecture.

```mermaid +render
flowchart TD
    A["User / Browser"] --> B["DNS"]
    B --> C["Load Balancer"]
    C --> D["Web Server"]
    D --> E["Application"]
    E --> F["Database"]
    E --> G["Cache"]
    F --> H["Persistent Storage"]

    style A fill:#263b55,stroke:#65aaff,color:#fff
    style C fill:#174d46,stroke:#55d6a5,color:#fff
    style E fill:#174d46,stroke:#55d6a5,color:#fff
    style F fill:#523c68,stroke:#c5a5ff,color:#fff
```

<!-- pause -->

**Key principle:** Every component has a responsibility.

<!-- end_slide -->

## NETWORK TOPOLOGY

A simple infrastructure layout using D2.

```d2 +render
direction: right

internet: Internet {
  shape: cloud
  style.fill: "#263b55"
  style.font-color: white
}

firewall: Firewall {
  shape: hexagon
  style.fill: "#9b3434"
  style.font-color: white
}

switch: Core Switch {
  style.fill: "#174d46"
  style.font-color: white
}

web: Web Servers {
  style.fill: "#263b55"
  style.font-color: white
}

db: Database {
  shape: cylinder
  style.fill: "#523c68"
  style.font-color: white
}

internet -> firewall -> switch
switch -> web
web -> db
```

<!-- end_slide -->

## CODE IS INFRASTRUCTURE

Example: provisioning a server with Ansible.

```yaml
- name: Configure web servers
  hosts: webservers
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

<!-- pause -->

The goal is simple:

**Repeatable. Predictable. Automated.**

<!-- end_slide -->

## AUTOMATION IN ACTION

A deployment pipeline.

```mermaid +render
flowchart LR
    A["Git Push"] --> B["Build"]
    B --> C["Test"]
    C --> D{"Tests pass?"}
    D -->|Yes| E["Deploy"]
    D -->|No| F["Rollback"]
    E --> G["Production"]
    F --> A
```

<!-- pause -->

A failed deployment should not become a production incident.

<!-- end_slide -->

## SECURITY IS NOT OPTIONAL

![image:width:55%](assets/cyber-security.jpg)

**Defense in depth**

- Network segmentation
- Least privilege
- Multi-factor authentication
- Centralized logging
- Regular patching
- Backups and recovery

<!-- end_slide -->

## THE MATHEMATICS OF COMPUTING

Rendered mathematical expressions.

```latex +render
\[
E = mc^2
\]
```

<!-- pause -->

```latex +render
\[
A = \pi r^2
\]
```

<!-- pause -->

```latex +render
\[
P(\text{failure}) = 1 - (1-p)^n
\]
```

*Illustrative probability of at least one failure across n independent components.*

<!-- end_slide -->

## THE TERMINAL IS YOUR CANVAS

![image:width:65%](assets/terminal.jpg)

**No browser. No PowerPoint. Just Markdown.**

```bash
presenterm demo.md
```

<!-- pause -->

Edit. Save. Reload. Present.

<!-- end_slide -->

<!-- jump_to_middle -->

# THANK YOU

**BUILD. AUTOMATE. SCALE.**

*The infrastructure is yours.*

<!-- end_slide -->

