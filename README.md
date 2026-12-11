<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-Premises Active Directory Deployed in the Cloud (Azure)</h1>

This lab builds a working Active Directory domain inside Azure virtual machines: a Windows Server domain controller and a Windows 10 client joined to the domain, then used to manage users and accounts.

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used</h2>

- Windows Server 2022
- Windows 10 (21H2)

<h2>High-Level Deployment and Configuration Steps</h2>

1. Create the domain controller and client VMs in the same Azure virtual network
2. Install Active Directory and promote the server to a domain controller
3. Create organizational units, an admin account, and bulk users with PowerShell
4. Join the client to the domain and allow domain users to sign in
5. Practice common help desk tasks: account lockouts, password resets, and disabling accounts

<h2>Deployment and Configuration Steps</h2>

**1. Set up the network and VMs**
- Create a resource group and virtual network in Azure.
- Create **DC-1** (Windows Server 2022) and set its private IP address to **static** so it never changes.
- Create **Client-1** (Windows 10) in the same virtual network, and set its DNS server to DC-1's private IP address. Restart Client-1.
- On DC-1, allow ICMP through Windows Firewall, then ping DC-1 from Client-1 to confirm they can reach each other.

**2. Install Active Directory**
- On DC-1, install the **Active Directory Domain Services** role.
- Promote DC-1 to a domain controller and create a new forest (for example, `mydomain.com`). Restart and sign back in as the domain user.

**3. Create OUs and accounts**
- In *Active Directory Users and Computers*, create the organizational units `_EMPLOYEES` and `_ADMINS`.
- Create an admin user (for example, `jane_admin`), add it to the **Domain Admins** group, and use this account from now on.

**4. Join the client to the domain**
- On Client-1, join the computer to the domain and restart.
- Confirm Client-1 now appears in *Active Directory Users and Computers*, and move it into a new `_CLIENTS` OU.
- Under *System Properties → Remote Desktop*, allow **Domain Users** to connect to Client-1.

**5. Create users in bulk**
- On DC-1, run a PowerShell script as `jane_admin` to create hundreds of user accounts in the `_EMPLOYEES` OU.
- Sign in to Client-1 as one of the new users to confirm the accounts work.

**6. Practice help desk tasks**
- Set an **account lockout policy** in Group Policy (*Account Lockout Policy*), then lock a user out with failed sign-ins.
- Unlock the account and reset the password in *Active Directory Users and Computers*.
- Disable and re-enable an account, and review the related events in **Event Viewer** on the domain controller and the client.
