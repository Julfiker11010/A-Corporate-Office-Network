# A Corporate Office Network

A Cisco Packet Tracer-based corporate network simulation developed for
**CSE405 -- Computer Networks** at **East West University**.

The project models the network infrastructure of **GreenTech Solutions
Ltd.**, connecting two office buildings---the **Head Office** and the
**Development Center**---through a routed network. It demonstrates IP
addressing, routing, centralized services, and access-controlled file
sharing.

## Project Overview

The simulated network provides:

-   Connectivity between two office buildings.
-   A routed network infrastructure using Cisco 2811 routers.
-   Centralized DNS, email, web, and FTP services.
-   A basic corporate intranet webpage.
-   FTP user accounts with different access permissions.
-   Network connectivity testing using `ping`.

## Network Components

  Component   Model          Quantity
  ----------- ------------ ----------
  Router      Cisco 2811            3
  Server      Generic               5
  Switch      Cisco 2950            5
  PC          Generic               8
  Laptop      Generic               1

The Packet Tracer topology and device connections are available in the
`.pkt` project file.

## Server IP Configuration

  Server       IP Address
  ------------ -----------------
  DNS          `192.168.0.163`
  Email        `192.168.0.164`
  Web Server   `192.168.0.165`
  FTP          `192.168.0.166`

## End-Device IP Configuration

  Device   IP Address
  -------- -----------------
  HR01     `192.168.0.66`
  HR02     `192.168.0.67`
  IT01     `192.168.0.99`
  IT02     `192.168.0.98`
  DEV01    `192.168.0.2`
  DEV02    `192.168.0.3`
  TEST01   `192.168.0.130`
  TEST02   `192.168.0.131`
  Laptop   `8.8.8.8`

> **Note:** These addresses are reproduced from the project report.
> Check the Packet Tracer file before reusing or changing the addressing
> scheme.

## Implemented Services and Features

### 1. DNS

A DNS service is configured with records for the corporate web and email
services. The report shows the following hostnames:

-   `www.greentech.com` → `192.168.0.165`
-   `mail.greentech.com` → `192.168.0.164`

### 2. Email

An email service is configured for communication between network users.
The configured email domain is:

`mail.GreenTech.com`

### 3. Web Server

A basic corporate intranet interface is hosted on the web server. It
represents the GreenTech Solutions Ltd. portal and includes navigation
sections such as Home, About Us, Services, and Contact IT.

### 4. FTP and Access Control

An FTP server is configured for file sharing. User accounts have
permission settings that control actions such as reading, writing,
deleting, renaming, and listing files.

### 5. Connectivity and Routing

The network uses routers to connect the different network segments and
buildings. Connectivity is checked with `ping`, and the report documents
successful FTP access and file-transfer operations.

## How to Open the Project

1.  Install and launch **Cisco Packet Tracer**.
2.  Clone or download this repository.
3.  Open `A Corporate Office Network.pkt` in Cisco Packet Tracer.
4.  Wait for the topology to load.
5.  Select the relevant PCs, servers, routers, or switches to inspect
    their configurations.
6.  Use the PC command prompt to test connectivity with
    `ping <destination-IP>`.
7.  Test the DNS, web, email, and FTP services from suitable end
    devices.

Service availability depends on the configurations saved in the Packet
Tracer file.

## Project Files

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `A Corporate Office Network.pkt`    Cisco Packet Tracer network
                                      topology and configuration

  `Project Report.pdf`                Project documentation, design
                                      details, configuration evidence,
                                      results, and conclusion

  `README.md`                         Project overview and instructions
  -----------------------------------------------------------------------

## Implementation Note

During implementation, the project encountered router-module and
interface configuration issues, including invalid IP configuration input
and cable-related connectivity errors. The router module was changed
from **NM-ESW-161** to **NM-2FE2W**, after which Layer 3 configuration
and routing could be implemented as described in the report.

## Acknowledgements

Special thanks to our team members, **Nowshin Amin Esha** and **Md
Akhlakuzzaman**, for their valuable contributions, cooperation, and
dedication throughout the development of this project. Their teamwork
and support played an important role in completing the network design,
configuration, simulation, and documentation.


This project was completed and submitted as part of the **CSE405 --
Computer Networks** course at the **Department of Computer Science and
Engineering, East West University**, under the supervision of:

**Rabea Khatun**\
*Faculty, Department of Computer Science and Engineering*\
*East West University*

**Semester:** Spring 2026\
**Submission Date:** 22 April 2026

------------------------------------------------------------------------

## Learning Outcomes

This project provided practical experience with:

-   Designing a multi-building corporate network.
-   Working with routers, switches, servers, and end devices in Cisco
    Packet Tracer.
-   Configuring IP addressing and routing.
-   Setting up DNS, email, web, and FTP services.
-   Applying basic FTP access permissions.
-   Troubleshooting network interface and connectivity problems.

------------------------------------------------------------------------

*This project was developed for academic purposes as part of the CSE405
Computer Networks course.*
