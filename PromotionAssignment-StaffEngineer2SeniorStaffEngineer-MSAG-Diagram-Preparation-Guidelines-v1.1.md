# TECHNICAL DIAGRAMS
## MSAG Guidelines and Approach with Examples (v1.1)

---

## Introduction

**Types of diagrams:**
- Solution / Process Diagram
- System Model
- Application's Design and Architecture

**Tools used:**
- MS Visio
- MS PowerPoint

---

## 1. SOLUTION / PROCESS DIAGRAMS

Representing the overall idea of the solution and the process of achieving the required system.

### 1.1 Solution Diagram — Showing Transition

A diagram showing the transition from the old system to the new system.

- Section describing existing system components
- Section describing the process of migration or transition
- Section describing the new system to be achieved after transition

> **Tip:** Use different color shades to map components belonging to each other across the diagram.

### 1.2 Solution Diagram — Expressing Entire Solution in One Compact Diagram

- Use icons to save space
- Use legends to describe the icons used in the diagram
- Use a boundary to show the scope of development or changes
- Use color shades to group components of the same context across the diagram

### 1.3 Solution Diagram — Data Flow Diagram

A diagram with arrows tagged with sequence numbers to show flow of data.

Example components represented:
- **Client:** Web Browser (MyWorkplace UI)
- **Web Server:** MyWorkplace Web Application, Cache (Workflow Metadata, Client Application Id, Notification Service URL)
- **Workflow Service:** Broker Services, Workflow Action Queue, Workflow Action Processor, Workflow Action Notification Sender, Workflow Notification Queue, Workflow Notification Listener Service
- **Workflow Processing Service:** Workflow Engine
- **Data Store:** DB (SQL Server 2008 R2) with Workflow Tables, SPs, Business Logic
- **External Systems / Applications**

> **Tip:** Tag the steps in sequence order so that data flow can be explained in the write-up.

### 1.4 Solution Diagram — Data Flow Diagram with Descriptions

A diagram having arrows tagged with numbers as well as descriptions.

> **Tip:** You can also describe the data flow in context if space permits.

---

## 2. SYSTEM MODEL

Depicts the holistic view of an existing or envisioned system/solution.

### 2.1 System Model as an Info-graphic

Visual representations of facts and knowledge to present complex information in one cohesive and compact diagram (Holistic View of Current System).

Example facts represented visually:
- 7 Office Locations
- 1K Total Users
- 44M Active Sessions
- 2 Lakh Records in DB / Hits per Day
- 30% Growth per Year
- 60 Ancillary Systems
- 190K Mainframe Process calls

> **Tips:**
> - Prepare these types of diagrams only when visual representation may become the key differentiating factor in quality standard.
> - Use big fonts to bring the viewer's attention to important facts.
> - Use 3D objects to bring perspective to the diagram.
> - Use arcs instead of straight arrows to join two components — it adds to the 3D perspective.
> - Apart from anything else, your imagination is the only limit.

### 2.2 System Model — Functional Aspect

A basic diagram covering functional components only.

- Should cover all areas like types of users, types of integration points, types of outputs, functional modules, etc.

> **Tip:** Prepare these types of diagrams for a wide range of audiences, especially when business users are to be targeted.

### 2.3 System Model — Technical Aspect

A basic diagram covering technical components: servers, deployment type, network type, data transmission, etc.

Example (E-Vital System):
- **Server Environment:** Web/App Server (MS .NET Web Application & Web Services), Database Server (SQL Server), Document Management System (Documentum), Reporting (SSRS)
- **Web Client Environment:** Desktop Browser (IE, Firefox, Safari, Chrome), Mobile Browser (iOS, Android, Windows)
- **External Entities:** External Service Consumers (Funeral Homes, Hospitals), External Service Providers (SSA, OCME, Payment Gateways)

> **Tips:**
> - Enclose each environment in a soft (dotted) boundary with a light grey shade background.
> - Use a second level of boundary in white background with a hard borderline in dark grey shade.
> - Show cross-boundary transactions with a broad arrow.
> - Show major components in a light shade of any color.

### 2.4 System Model — Using Icons and Graphics

Diagrams having icons and images to express more in fewer words.

> **Tips:**
> - Use icons or images freely to make the diagram more visually appealing.
> - Icons within a block must be well aligned to any one side across the diagram.

### 2.5 System Model — Tagging Components

Components can be tagged (e.g., with alphabets A, B, C, D or numerics) so they can be referred to in the solution approach content.

> **Tip:** Pointing to diagram components with simple tags helps in writing compact and concise content.

### 2.6 System Model — Arrows

A network diagram using different kinds of arrows to represent different contexts.

- **Blue Arrow:** Communication with external entities
- **Black Dash Arrow:** Redirection or switching (can also represent indirect communication)
- **Solid Arrows:** Any important or major communication line
- **Simple Black Arrows:** Internal communication

### 2.7 System Model — Comparing Old with Proposed System

Show a diagram of the current system alongside a diagram of the proposed system.

> **Tip:** Note the colors highlighting the differences from the older system and the usage of legends at the bottom of the diagram.

### 2.8 System Model — Showing Alternative Technology Options

You can show multiple technology options in case any one is not finalized (e.g., SQL Server 2000 DB **OR** MarkLogic).

> **Tips:**
> - Only one is recommended — refer to details section.
> - Express your intent too.

### 2.9 System Model — Showing Alternate Solution Options

You can show multiple solution paths if any one of them is not finalized (e.g., Option 1 vs Option 2).

> **Tip:** Express your intent in the form of legends at the bottom of the diagram.

### 2.10 System Models — Other Examples

System models in different schemes of colors and design (e.g., Quick Estimate application, NYC Data Center with Web/Middle/Data Tiers, Disaster Recovery Site, Data Warehouse, etc.).

---

## 3. APPLICATION / COMPONENT LOGICAL ARCHITECTURE DIAGRAM

### 3.1 Application Architecture — Advanced

A diagram showing deployment/process-level details of an application (e.g., NYC.gov SharePoint 2013 Platform's Internal Architecture — zones, authentication providers, application pools, web applications, database settings, etc.).

> **Tips:**
> - Use Visio to prepare a detailed application architecture if required.
> - Use labels on the left side to name the layer being discussed on the right side.
> - Keep the same color for both.

### 3.2 Application Architecture — Basic

Example (e-Vital Web Application) shown in vertical stack format:
- **End Users:** Web Browser Client (IE, Firefox, Chrome, Safari), External Service Consumers (Hospitals, etc.)
- **Presentation Layer:** ASP.NET MVC 4.0, HTML5 Views, JS, CSS, SSRS Report Viewer
- **Service Layer:** Service Interfaces (WCF)
- **Business Layer:** Application Facade, Functional Modules (Event Reporting, Order Management, Finance and Accounting, Admin)
- **Integration Layer:** Adaptors, Service Agents (Proxies)
- **Data Layer:** Data Access Components (LINQ to Entities/Custom), Data Helpers/Mappers/Utilities
- **Cross-cutting concerns (Application Framework Services):** Configuration, Caching, Logging, Exception Handling, Communication, Security
- **Backend:** Database Server (SQL Server 2012, SSRS, SSAS, SSIS Jobs), Document Management Server (Documentum 6.5), Authentication Services (Active Directory, SSO)

> **Tips:**
> - Identify and show the type of users at the top of the diagram.
> - Identify and show external service consumers connecting to the service layer.
> - Use a cloud to represent Internet connectivity.
> - Show different layers in vertical stack format.
> - Show cross-cutting concerns as a common layer.
> - Identify other servers and their connectivity with the application at the bottom of the diagram.

### 3.3 Application Architecture — Comparing Two Architectures

- On the **left side:** the current application architecture
- On the **right side:** the proposed application architecture (with a different background color)

> **Tips:**
> - Show application logical layers traversing across both sections.
> - Show common components in both sections.

---

## 4. OTHER TECHNIQUES

### 4.1 Making Transparency to Our Best Use

Example: Logical View of NYC.gov SharePoint 2013 Portal (Features, Content Management, Core Platform Features, User Roles, etc.).

> **Tips:**
> - Use a transparency factor of around 40–50% to compose different blocks within each other.
> - Transparency gives a more aesthetic look by avoiding strikingly different shades of color.
> - Example: white color with 50% transparency creates a shade similar to the background.
> - Example: yellow color with 50% transparency used for both container and sub-components.

---

## Summary of Guidelines

- Use light shades of color
- Use professional colors — black, white, and shades of grey, blue, light green, baby pink, etc.
- Align all corners of the components
- Keep an equal gap between different components
- Consider a top-to-down and left-to-right approach
- Use minimum arrows
- Give different shades to arrows to represent internal and external communication