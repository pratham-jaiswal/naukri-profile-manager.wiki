# Oracle Cloud VM Setup

This guide walks you through creating an Ubuntu virtual machine on Oracle Cloud and connecting to it over SSH. The VM will host Naukri Profile Manager.

## 1. Create an Oracle Cloud account

Visit [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/) and sign up.

Oracle Cloud offers Free Tier resources that may be sufficient to run this project. Availability depends on your account, region, capacity, and current Free Tier limits.

**To stay within Free Tier:**
- Select resources explicitly eligible for your account's Free Tier.
- Review the estimated cost and resource limits before creating the instance.
- Do not upgrade to a paid account if you intend to remain on Free Tier.
- Oracle may require payment-card verification during signup.

Once your account is ready, sign in to the [Oracle Cloud Console](https://cloud.oracle.com/).

## 2. Create a Virtual Cloud Network (VCN)

A Virtual Cloud Network (VCN) is the private network in which your VM will operate.

1. Open the navigation menu (☰) in the Oracle Cloud Console.
2. Navigate to **Networking → Virtual Cloud Networks**.
3. Select the appropriate compartment.
4. Click **Create VCN**.
5. Enter the following values:

| Setting | Value |
|---|---|
| Name | `naukri-vcn` |
| IPv4 CIDR Block | `10.0.0.0/16` |

6. Leave other settings at their defaults unless your environment requires otherwise.
7. Click **Create VCN**.
8. Open the newly created `naukri-vcn`.

![Oracle Cloud VCN creation form](https://github.com/user-attachments/assets/5f77c5a5-cd31-44c7-a22e-a4517e334e0d)

*Figure 1: Creating the `naukri-vcn` network with the IPv4 CIDR block `10.0.0.0/16`.*

## 3. Create a regional public subnet

A subnet is a smaller IP address range inside your VCN. The VM will be attached to this subnet.

1. Open `naukri-vcn`.
2. Navigate to the **Subnets** tab or the Subnets section under the VCN's resources.
3. Click **Create Subnet**.
4. Enter the following values:

| Setting | Value |
|---|---|
| Name | `naukri-public-subnet` |
| Subnet Type | Regional |
| IPv4 CIDR Block | `10.0.1.0/24` |
| Subnet Access | Public Subnet |

5. Leave other settings at their defaults unless required.
6. Click **Create Subnet**.

![Oracle Cloud subnet creation form](https://github.com/user-attachments/assets/0e145f79-0269-4c0c-9528-57bc61eddb80)

*Figure 2: Creating a regional public subnet named `naukri-public-subnet` using `10.0.1.0/24`.*

## 4. Configure internet connectivity for the VCN

The VM needs internet connectivity to download dependencies, clone the repository, and communicate with Naukri and Discord.

Open `naukri-vcn` before completing the following steps. Oracle may create some networking resources automatically, depending on how the VCN was created. **Check whether each resource already exists before creating it**, so you do not create duplicates.

### 4.1 Create an Internet Gateway

1. Open naukri-vcn.
2. Open the **Gateways** tab, or locate the Gateways section in the VCN resources.
3. Scroll down to **Internet Gateways**.
4. Click **Create Internet Gateway**.
5. Enter the following values:

| Setting | Value |
|---|---|
| Name | `naukri-internet-gateway` |
| Compartment | The same compartment as `naukri-vcn` |
| Enabled | Yes, if this option is displayed |

6. Click **Create Internet Gateway**.

If an enabled Internet Gateway already exists in this VCN, use it instead of creating another one.

### 4.2 Create a Route Table

The route table tells the VCN where to send traffic destined for the public internet.

1. Return to `naukri-vcn`.
2. Open the **Routing** tab, or locate **Route Tables** under the VCN's resources.
3. Click **Create Route Table**.
4. Enter the following values:

| Setting | Value |
|---|---|
| Name | `naukri-public-route-table` |
| Compartment | The same compartment as `naukri-vcn` |

5. Add a route rule with these values:

| Route Rule Setting | Value |
|---|---|
| Target Type | Internet Gateway |
| Destination Type | CIDR Block, if displayed |
| Destination CIDR Block | `0.0.0.0/0` |
| Target | `naukri-internet-gateway` |

6. Click **Create** to save the route table and its rule.

If the console creates the route table before allowing you to add rules, open the new route table, choose **Add Route Rules**, enter the values above, and save.

If an appropriate route table and rule already exist, verify that the destination is `0.0.0.0/0` and the target is the Internet Gateway. You do not need to create a duplicate.

### 4.3 Associate the route table with the public subnet

Creating a route table does not automatically mean that your subnet uses it.

1. Return to `naukri-vcn`.
2. Open **Subnets**.
3. Click `naukri-public-subnet`.
4. Find its **Route Table** setting or associated route table in the subnet details.
5. If it is not already using `naukri-public-route-table`, edit the subnet's route table association and select `naukri-public-route-table`.
6. Save the change.

### 4.4 Configure the Security List

A Security List controls which network traffic can enter or leave VNICs in the associated subnet. For this setup, SSH access is restricted to your device's public IP address, while the existing ICMP rules and HTTP rule are retained.

1. Return to `naukri-vcn`.
2. Open the **Security** tab, or locate **Security Lists** under the VCN's resources.
3. Open the Security List associated with `naukri-public-subnet`. You can use the default Security List if it already exists.
4. If no suitable Security List exists, click **Create Security List**, enter the following values, and create it:

   | Setting | Value |
   |---|---|
   | Name | `naukri-security-list` |
   | Compartment | The same compartment as `naukri-vcn` |

5. If you created a new Security List, associate it with `naukri-public-subnet` before continuing.
6. Open **Ingress Rules** and configure the rules below. Retain the existing ICMP and HTTP rules unless your requirements change.

| Stateless | Source CIDR | IP Protocol | Source Port Range | Destination Port Range | Type and Code | Description |
|---|---|---|---|---|---|---|
| No | `YOUR_PUBLIC_IP/32` | TCP | All | `22` | — | SSH access from my IP |
| No | `0.0.0.0/0` | ICMP | — | — | Type 3, Code 4 | Destination Unreachable: Fragmentation Needed |
| No | `10.0.0.0/16` | ICMP | — | — | Type 3 | Destination Unreachable |
| Yes | `0.0.0.0/0` | TCP | All | `80` | — | Allow HTTP Connections |

**Configure the SSH rule**

The first rule must use your computer's public IPv4 address, not the Ubuntu VM's public IP.

1. Open [whatismyip.com](https://www.whatismyip.com/) in a browser on the computer you will use to connect to the VM.
2. Copy the public IPv4 address shown.
3. In the SSH rule, set **Source** to that address followed by `/32`.

   For example, if your public IP is `203.0.113.25`, use `203.0.113.25/32`. This is an example address; replace it with your actual public IP.

4. Set **IP Protocol** to TCP and **Destination Port Range** to `22`.
5. Keep **Stateless** set to No.
6. Save the rule.

## 5. Create an Ubuntu instance

1. Open the navigation menu (☰).
2. Navigate to **Compute → Instances**.
3. Select the appropriate compartment.
4. Click **Create Instance**.

### 5.1 Basic information

Configure the instance:

| Setting | Value |
|---|---|
| Name | `naukri-vm` |
| Image | An Ubuntu LTS image |
| Shape | `VM.Standard.A1.Flex`, if available and Free Tier eligible |
| Capacity Type | On-demand, if displayed |

`VM.Standard.A1.Flex` uses ARM architecture and is a reasonable starting point for this project. If it is unavailable or ineligible for your account, choose another shape explicitly eligible for your Free Tier allowance.

Oracle Free Tier availability and capacity can vary by region. Do not assume that a shape is free simply because it appears in the list. Review the displayed cost and eligibility before creating the instance.

![Oracle Cloud instance creation and shape selection](https://github.com/user-attachments/assets/5e566e3b-3c93-42e9-9e37-94a9b0c1c400)

*Figure 3: Selecting an Ubuntu image and an instance shape. Choose a shape eligible for your account's Free Tier.*

### 5.2 Security

Keep the default security settings unless you have a specific reason to change them. SSH access will be controlled through your network rules and SSH key pair.

### 5.3 Networking

Configure the primary VNIC (Virtual Network Interface Card):

| Setting | Value |
|---|---|
| Primary VNIC name | `naukri-primary-vnic` |
| Virtual Cloud Network | `naukri-vcn` |
| Subnet | `naukri-public-subnet` |
| Private IPv4 address assignment | Automatically assign from the subnet's IPv4 range |
| Public IPv4 address assignment | Automatically assign a public IPv4 address |

If the console offers a choice between creating a new VNIC and selecting an existing network, select the VCN and subnet you created earlier.

![Oracle Cloud instance networking configuration](https://github.com/user-attachments/assets/3bb9d722-adb3-4326-b3a8-eaf65f707cb1)


*Figure 4: Attaching the instance to `naukri-vcn` and `naukri-public-subnet`, with automatic public IPv4 assignment enabled.*

### 5.4 Configure SSH keys

SSH keys allow you to authenticate to the VM without using an SSH password.

Choose this option **Generate a key pair for me**. If you generate a new key pair, download the public and private key before leaving the creation page.

**Keep the private key secure.** Do not commit it to GitHub, or share it with anyone. Anyone with access to the private key may be able to access your VM if its corresponding public key is authorized.

### 5.5 Storage

Keep the default boot-volume settings for a basic deployment.

### 5.6 Create the instance

Review the configuration and click **Create**.

Wait until the instance reaches the **Running** state. Its public IP address and connection details will appear on the instance details page.

## 6. Find the public IP address and username

1. Open the newly created instance.
2. On the instance details page, locate **Public IP Address**.
3. Note the operating-system username. For a standard Oracle Ubuntu image, this is usually `ubuntu`.

You will need three values:

- Public IP address of the VM
- SSH username
- Path to your private SSH key on your computer

![Oracle Cloud instance details showing the public IP address and connection information](https://github.com/user-attachments/assets/0b4e8d9d-5f42-4678-a26a-177fe799804d)

*Figure 5: Finding the VM's public IP address and connection details. The username for a standard Ubuntu image is usually `ubuntu`.*

## 7. Connect to the VM over SSH

SSH is available on Windows, Linux, and macOS. You do not need a separate SSH application if your operating system already has an SSH client.

Before connecting, confirm that:

- The instance is running.
- It has a public IP address.
- You have the private key corresponding to the public key installed on the instance.

### Windows 10/11

Windows includes an OpenSSH client on supported installations.

**Option A — PowerShell**

1. Open PowerShell.
2. Locate the private key you downloaded.
3. Run the following command, replacing the placeholders:

```powershell
ssh -i "C:\path\to\private-ssh-key.key" ubuntu@PUBLIC_IP_ADDRESS
```

Example using a key stored in your user profile:

```powershell
ssh -i "$env:USERPROFILE\.ssh\oracle-naukri.key" ubuntu@203.0.113.10
```

The IP address above is only an example; replace it with the actual public IP shown in Oracle Cloud.

### Linux

Open a terminal and run:

```bash
chmod 600 /path/to/private-ssh-key.key
ssh -i /path/to/private-ssh-key.key ubuntu@PUBLIC_IP_ADDRESS
```

If the key is in your SSH directory:

```bash
ssh -i ~/.ssh/oracle-naukri.key ubuntu@PUBLIC_IP_ADDRESS
```

### macOS

Open Terminal and run:

```bash
chmod 600 /path/to/private-ssh-key.key
ssh -i /path/to/private-ssh-key.key ubuntu@PUBLIC_IP_ADDRESS
```

For a key in your SSH directory:

```bash
ssh -i ~/.ssh/oracle-naukri.key ubuntu@PUBLIC_IP_ADDRESS
```

### First connection

On your first connection, SSH may ask you to confirm the server's host key fingerprint. Verify the fingerprint using a trusted source where possible, then accept it if it matches.

Once connected, you should see an Ubuntu shell prompt similar to:

```text
ubuntu@naukri-vm:~$
```

You are now connected to the VM.

### If SSH reports that the private key permissions are too open

**Windows:** Open PowerShell and restrict access to the private-key file. Replace the path with the actual file path:

```powershell
$key = "C:\path\to\private-ssh-key.key"
$me = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name

icacls $key /inheritance:r
icacls $key /grant:r "${me}:(R)"
icacls $key
```

This changes permissions on the specified key file, not your entire drive. Check the resulting permissions before reconnecting.

**Linux/macOS:** Use `chmod 600` on the private-key file as shown above.

### Common SSH errors

**`Permission denied (publickey)`**

- Check that you used the correct username.
- Check that the private key corresponds to the public key configured for the instance.
- Check the private key path and file permissions.

**`Connection timed out`**

- Check that the instance is running and has a public IP.
- Check the subnet's route table and Internet Gateway.
- Check the subnet's Security List and any attached NSG to ensure TCP port `22` is allowed from your client IP.

**`Connection refused`**

- Verify the instance's SSH service is running.
- Check the instance's operating-system firewall and SSH configuration.

## 8. Verify the Ubuntu server

After connecting, run:

```bash
whoami
lsb_release -a
timedatectl
```

Confirm that:

- You are logged in as the expected user.
- The operating system is Ubuntu.
- The VM's timezone is the one you intend to use for scheduling.

Naukri Profile Manager's scheduler uses the VM's system-local timezone. If you want the schedule to run in Indian Standard Time, confirm that `timedatectl` reports `Asia/Kolkata`.

## Next step

Continue to [Install and Configure](Install-and-Configure) to install the project dependencies, clone the repository, configure `.env`, and set up the scheduler.