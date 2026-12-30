# Tickets Manager

An advanced BDFD ticket system built on **Components V2**, featuring support for multiple independent panels/systems, customizable departments, forms, transcripts, user blocking, and an automatic queue.

## Table of Contents

- [Requirements / Required Variable](#requirements--required-variable)
- [1.0 Multiple ticket systems](#10--multiple-ticket-systems)
- [2.0 Global configuration](#20--global-configuration)
  - [2.0.1 Global category](#201--global-category)
  - [2.0.2 Logs channel](#202--logs-channel)
  - [2.0.3 Ticket naming](#203--ticket-naming)
  - [2.1 Panel message](#21--panel-message)
  - [2.2 Response messages](#22--response-messages)
  - [2.3 Transcripts](#23--transcripts)
  - [2.4 Admin roles](#24--admin-roles)
  - [2.5 Staff roles](#25--staff-roles)
  - [2.6 Preferences](#26--preferences)
  - [2.7 Ticket limits](#27--ticket-limits)
    - [2.7.1 Server limit](#271--server-limit)
    - [2.7.2 User limit](#272--user-limit)
    - [2.7.3 Department limit](#273--department-limit)
  - [2.8 Ticket queue system](#28--ticket-queue-system)
  - [2.9 Global form (questions on open)](#29--global-form-questions-on-open)
  - [2.10 User blocking](#210--user-blocking)
    - [2.10.1 Block user](#2101--block-user)
    - [2.10.2 Unblock user](#2102--unblock-user)
- [3.0 Multiple departments](#30--multiple-departments)
  - [3.1 Department configuration](#31--department-configuration)
  - [3.2 Department style](#32--department-style)
  - [3.3 Custom category for this department](#33--custom-category-for-this-department)
  - [3.4 Logs channel for this department](#34--logs-channel-for-this-department)
  - [3.5 Welcome message](#35--welcome-message)
  - [3.6 Allowed roles](#36--allowed-roles)
  - [3.7 Department form](#37--department-form)
- [4.0 Placeholders (tags)](#40--placeholders-tags)
  - [4.1 General placeholders](#41--general-placeholders)
  - [4.2 Ticket name placeholders](#42--ticket-name-placeholders)
  - [4.3 Form placeholders](#43--form-placeholders)
- [5.0 Important](#50--important)
- [6.0 Support](#60--support)
- [7.0 Credits](#70--credits)

---

## ⚙️ Requirements / Required Variable

To get the entire system up and running, you only need to create **one variable** in BDFD:

| Name | Initial value |
| :--- | :--- |
| `ticketsManagerBytico.oficial` | *(empty)* |

The system automatically handles everything else 😉.

### Main Commands

| Command | Description |
| :--- | :--- |
| `<yourBotPrefix>ticket-config` | Opens the main menu to start configuring the ticket systems |
| `<yourBotPrefix>ticket-panel` | Activates / publishes the ticket panel |
| `<yourBotPrefix>ticket-stats` | Displays the system's ticket support statistics |
| `<yourBotPrefix>ticket-staff` | Displays the support statistics for a staff member |
| `<yourBotPrefix>ticket-blocked` | Blocks or unblocks users from the ticket system |

> **Note:** These sub-prefixes (`ticket-config`, `ticket-panel`, `ticket-stats`, `ticket-staff`, and `ticket-blocked`) can be easily edited in the code.

---

## 1.0 📍 Multiple ticket systems

Create up to **5 completely independent ticket systems (panels)** within a single server, each with its own configuration, staff, limits, and departments.

## 2.0 🗃️ Global configuration

Each ticket system has its own general settings that define the baseline behavior of its channels and workflows.

### 2.0.1 📂 Global category

Sets the default category where ticket channels for this system are created.

### 2.0.2 ✉️ Logs channel

Sets the channel where system history is sent: opening, claiming, unclaiming, closing, deleting, and ratings.

### 2.0.3 🪪 Ticket naming

Configures the template used to name channels or threads when a ticket is opened.

### 2.1 📃 Panel message

Defines the text or header shown alongside the department options when publishing/activating the ticket panel.

### 2.2 📝 Response messages

Customize automated messages for each lifecycle event:

- Claiming a ticket
- Unclaiming a ticket
- Opening a ticket
- Closing a ticket
- Deleting a ticket
- Rating support
- Global ticket welcome message

### 2.3 📖 Transcripts

Enables or configures transcript exports when closing/archiving a ticket. Transcripts are sent to both the configured **logs channel** and via **DM** to the user who opened the ticket.

### 2.4 👑 Admin roles

Configures the roles authorized to manage and configure the server's ticket systems (up to **5 roles**).

### 2.5 👔 Staff roles

Defines the roles with operational access to the system's tickets (up to **5 roles**).

### 2.6 🔩 Preferences

Adjusts general support rules:

- Whether a reason is required when opening a ticket
- Enabling or disabling the ticket claim system
- Permissions for who can close tickets

### 2.7 📁 Ticket limits

Controls concurrent open tickets to prevent server clutter or user abuse.

#### 2.7.1 📁 Server limit

Sets the maximum number of open tickets allowed at once in the system. Once reached, no new channels can be opened until one is closed and deleted—unless the queue system is enabled, in which case the request waits in line.

#### 2.7.2 📁 User limit

Limits how many open tickets a single user can keep across all departments in the system.

#### 2.7.3 📁 Department limit

Limits how many open tickets a user can have within a single department.

### 2.8 📬 Ticket queue system

Stores requests when the server's open-ticket cap is reached and opens them automatically as slots free up. Supports up to **30 queued tickets**.

### 2.9 📚 Global form (questions on open)

Configures questions asked before opening a ticket to gather context about the user's issue.

### 2.10 🚫 User blocking

Controls access to the ticket system to prevent spam, abuse, or misuse by specific users.

#### 2.10.1 ⛔ Block user

Blocks a user from the system for a specified duration (for example, using `s`, `m`, `h`, or `d`) along with a reason. While the block is active, the user cannot open new tickets—ideal for moderating users who misuse the system.

#### 2.10.2 ✅ Unblock user

Lets you select a currently blocked user to remove the restriction immediately so they can open tickets again.

## 3.0 🏷️ Multiple departments

Each system supports up to **12 departments** (for example: *Support*, *Billing*, *Reports*), each with its own options.

### 3.1 🏷️ Department configuration

Each department can use custom settings or inherit the system's global configuration when no override is needed.

### 3.2 🔖 Department style

Customizes how the department appears in the panel: **icon**, **name**, and **description**.

### 3.3 📂 Custom category for this department

Defines a specific category where ticket channels for this department are opened exclusively. If left unconfigured, the system falls back to the **global category**.

### 3.4 ✉️ Logs channel for this department

Sets a dedicated channel for this department's activity history (opening, claiming, closing, deleting, and ratings). If left unconfigured, logs are sent to the **global logs channel**.

### 3.5 👋 Welcome message

Defines a custom initial message when a ticket is opened in this department. If not configured, the system's global welcome message is used.

### 3.6 🔧 Allowed roles

Restricts the department so only users holding at least one configured role can open it (up to **5 roles**). Ideal for VIP support, partnerships, or internal teams.

### 3.7 📚 Department form

Defines department-specific questions. If not configured, the system's global form is used.

## 4.0 📌 Placeholders (tags)

Dynamic tags available to customize embeds, channel names, and system responses.

### 4.1 📌 General placeholders

| Tag | Description |
| :--- | :--- |
| `{owner_ticket.mention}` | Mentions the user who opened the ticket |
| `{staffRole.mention}` | Mentions the configured staff roles |
| `{staff.mention}` | Mentions the staff member interacting with the controls |

### 4.2 📌 Ticket name placeholders

| Tag | Description |
| :--- | :--- |
| `{ticket.number}` | Sequential ticket number |
| `{dept.icon}` | Department icon |
| `{dept.name}` | Department name |
| `{owner_ticket.nickname}` | Name of the user who opened the ticket |

### 4.3 📌 Form placeholders

Injects submitted form questions and answers into the ticket welcome message:

| Tag | Description |
| :--- | :--- |
| `{question1.name}` | Question 1 text |
| `{question1.response}` | Answer to question 1 |
| `{question2.name}` | Question 2 text |
| `{question2.response}` | Answer to question 2 |
| `{question3.name}` | Question 3 text |
| `{question3.response}` | Answer to question 3 |
| `{question4.name}` | Question 4 text |
| `{question4.response}` | Answer to question 4 |
| `{question5.name}` | Question 5 text |
| `{question5.response}` | Answer to question 5 |

## 5.0 ⚠️ IMPORTANT

Any modification made to the system's code, variables, structure, or internal configuration will **automatically void your eligibility for support**.

## 6.0 💬 Support

If you need help with the system or with BDFD in general, you can join either of the following Discord servers:

- **Official Server (TicoBDFD | Soporte):** https://discord.gg/YyAKWUXKtH
- **The BDS World Server (BDFD support):** https://discord.gg/xxAuBcRDy6

## 7.0 🙌 Credits

- **Developer:** [Tico#](https://discord.com/users/635160512832733185)
- **API (Transcript):** [Edgajuman](https://discord.com/users/836623013641191464)
  - **Web:** [Akiomae](https://akiomae.xyz/)
- **Tester:** [TwisSpark](https://discord.com/users/990122876411727882)
