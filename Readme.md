# Task 2: Operating System Security Fundamentals (Linux & Windows)

## 📌 Overview

This repository documents the step-by-step work completed for **Task 2 of the Cyber Security Internship**, which focuses on understanding and applying **Operating System (OS) security fundamentals** on **Linux and Windows** systems.

The task emphasizes OS hardening, user and permission management, firewall configuration, and reducing the system attack surface.

---

## 🧩 Step-by-Step Implementation

### Step 1: Set Up the Environment

- Installed **Oracle VirtualBox** on the host machine
    
- Downloaded and installed **Ubuntu Linux ISO**
    
- Created a new virtual machine and completed Ubuntu installation
    

**Purpose:** To safely practice security configurations without affecting the host system

---

### Step 2: Explore User Accounts & Privileges

- Listed existing users and groups
    
- Understood the difference between:
    
    - **Root (Administrator) user**
        
    - **Normal (Standard) user**
        
- Verified sudo privileges for administrative tasks
    

**Purpose:** To understand how privilege separation improves security

---

### Step 3: Learn File Permissions in Linux

- Checked file permissions using:
    
    ```bash
    ls -l
    ```
    
- Modified permissions using:
    
    ```bash
    chmod
    ```
    
- Changed file ownership using:
    
    ```bash
    chown
    ```
    
- Understood read (r), write (w), and execute (x) permissions for:
    
    - Owner
        
    - Group
        
    - Others
        

**Purpose:** To control who can access or modify system files

---

### Step 4: Understand Administrator vs Standard User

- Performed administrative actions using `sudo`
    
- Observed restricted access for normal users
    
- Learned why daily activities should not be done as root
    

**Purpose:** To reduce risk from accidental or malicious system changes

---

### Step 5: Enable and Configure Firewall

#### On Linux (UFW):

- Enabled firewall using:
    
    ```bash
    sudo ufw enable
    ```
    
- Checked firewall status:
    
    ```bash
    sudo ufw status
    ```
    

#### On Windows:

- Accessed **Windows Defender Firewall**
    
- Verified firewall status for public and private networks
    

**Purpose:** To block unauthorized network access

---

### Step 6: Identify Running Processes & Services

- Listed active processes using:
    
    ```bash
    ps
    top
    ```
    
- Viewed running services using:
    
    ```bash
    systemctl list-units --type=service
    ```
    

**Purpose:** To monitor what is running on the system

---

### Step 7: Disable Unnecessary Services

- Identified services not required for normal operation
    
- Disabled unused services using:
    
    ```bash
    sudo systemctl disable <service-name>
    ```
    

**Purpose:** To reduce the system attack surface

---

### Step 8: Document OS Hardening Best Practices

- Applied the **principle of least privilege**
    
- Kept system updated
    
- Used strong passwords
    
- Enabled firewall
    
- Disabled unnecessary services
    

**Purpose:** To ensure long-term system security.