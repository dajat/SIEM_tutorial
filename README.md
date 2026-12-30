![Azure Sentinel](https://imgur.com/KZABVk7.png)

> **Historical lab — do not follow the original exposure steps as written.** The screenshots document an older exercise that allowed broad inbound traffic, disabled Windows Firewall, and used the legacy MMA-based custom-log workflow. Do not reproduce those settings on a public or production VM. The Microsoft Monitoring Agent (MMA) was retired on August 31, 2024; use Azure Monitor Agent (AMA) and Data Collection Rules (DCRs) for a new deployment.

In this tutorial, it demonstrates the setup process of Azure Sentinel, a robust Security Information and Event Management (SIEM) solution. Azure Sentinel is connected to a live virtual machine, which serves as a dynamic honeypot. Also, this tutorial will show you how to ingest logs (using a custom query) from the virtual machine into a log analytic workspace. Next, we employ a custom PowerShell script to extract the geolocation data of these attackers and visually plot their activities on the Azure Sentinel Map, providing a compelling and educational experience.

## Technologies and Environment Used

- Microsoft Sentinel

- Microsoft Azure

- Log Analytics Workspace

- Remote Desktop Connection

- IP Geolocation

- Powershell ISE

## Step 1: Create a Virtual Machine in Azure

![SIEM tutorial image](https://imgur.com/KeGdKPH.png)

1. Begin by accessing Azure's Virtual Machine creation process. You can do this by following these steps:
   - Start by typing "Virtual Machine" in the search bar.
   - Choose a name for your resource group to help organize your resources effectively.

2. Next, you'll configure the virtual machine itself:
   - Name your virtual machine.
   - Choose the desired region for deployment.
   - Select the appropriate operating system image.
   - Pick the desired virtual machine size.
   - Set up a username and password for accessing the virtual machine.

3. Now, let's configure the network settings under the Networking tab:
   - Configure the Network Interface Card (NIC) for network security.
   - Choose to create a new firewall to manage network security effectively.
   - Opt for the "Advanced" option under NIC network security group settings.
   - Create a new network security group or customize an existing one. You can remove the default settings as needed.
   - Do not allow "Any" inbound traffic. Allow only the management ports required by the lab, from a trusted administrator IP/CIDR or through Azure Bastion. Keep all other inbound traffic denied.

4. After editing the network security group to your satisfaction, proceed to review your virtual machine configuration:
   - Click on "Review + Create" to ensure all settings are accurate and as intended.

5. Once you've verified your settings, initiate the deployment process by clicking on "Create."

## Step 2: Create Log Analytics Workspace

  ![SIEM tutorial image](https://imgur.com/9x6hRuD.png)
  ![SIEM tutorial image](https://imgur.com/F5cb6Dz.png)
  ![SIEM tutorial image](https://imgur.com/mmGQW5e.png)

1. **Access Log Analytics Creation**:
   - Begin by opening the Azure portal.
   - In the search bar, type "Log Analytics" and select "Create Log Analytics workspace."

2. **Workspace Configuration**:
   - In the workspace configuration:
     - Choose the resource group previously created.
     - Provide a descriptive name for the Log Analytics workspace.
     - Click "Review + Create," then select "Create" to initiate the workspace creation process.

3. **Access Microsoft Defender for Cloud Settings**:
   - Navigate to "Microsoft Defender for Cloud" settings.

4. **Workspace Selection**:
   - Within the Defender settings, locate the dropdown menus for "Tenant" and "Azure Subscription."
   - From these dropdowns, select the Log Analytics workspace that you previously created.

5. **Microsoft Defender Configuration**:
   - Within the selected workspace, navigate to "Defender Plans."
   - Enable "Microsoft Defender" and ensure that "SQL servers" is turned off.
   - After making these selections, click "Save" to confirm your choices.

6. **Data Collection Configuration**:
   - For a current deployment, configure Azure Monitor Agent and a Data Collection Rule for only the Windows Security events required by the exercise. Do not collect every event by default; confirm the table schema and ingestion volume before expanding collection.

## Step 3: Log Analytics Continued

  ![SIEM tutorial image](https://imgur.com/3sfn4Vo.png)
  ![SIEM tutorial image](https://imgur.com/ftVaFq9.png)
  ![SIEM tutorial image](https://imgur.com/l9WMLI1.png)
  ![SIEM tutorial image](https://imgur.com/h9uG5Ef.png)

1. **Connect the Virtual Machine to Log Analytics Workspace**:
   - Install Azure Monitor Agent on the VM and associate a Data Collection Rule that sends the required Windows Security events to the Log Analytics workspace. The old workspace Connect/MMA steps shown in the historical screenshots are not the current agent onboarding path. See the Microsoft [MMA to AMA migration guidance](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-migration).

2. **Create a New Microsoft Sentinel**:
   - Now, search for "Microsoft Sentinel" in the Azure portal.
   - Create a new Microsoft Sentinel instance.
   - Select the previously created Log Analytics workspace for integration.
   - Click "Add" to confirm the workspace selection.

3. **Access the Virtual Machine**:
   - Return to your virtual machine setup.
   - Retrieve the IP address of the virtual machine, which you'll need for remote access.
   - Open the Remote Desktop application and use this IP address to log in securely.

4. **Focus on Audit Failures**:
   - In this tutorial, our primary focus will be on identifying audit failures with event ID 4625. These represent potential attackers attempting brute force attacks.

5. **Adjust Firewall Settings**:
   - Keep Windows Defender Firewall enabled. Do not disable the domain, private, or public firewall profiles.
   - If remote administration is required, add only the narrow inbound rule needed from the trusted administrator source or use Azure Bastion.
   - Validate the required path with Test-NetConnection and inspect the NSG effective rules. A successful ping is not a substitute for checking the application port.

## Step 4: Download PowerShell Script

![SIEM tutorial image](https://imgur.com/aB5fC5q.png)

**Execute in PowerShell ISE on the Virtual Machine:**

- Begin by launching PowerShell ISE on the Virtual Machine.
- The historical geolocation enrichment used a third-party API key. Never hard-code an API key in a script or commit it to Git. Use a secret store or a protected environment variable and review the provider’s data-handling terms.

**Configure IP Geolocation**:
- Create an account with an IP Geolocation service.
- Paste your API key obtained from the IP Geolocation service to enable location-based functionality.

## Step 5: Create Custom Log

![SIEM tutorial image](https://imgur.com/tQhIDAu.png)
![SIEM tutorial image](https://imgur.com/Afy3eg3.png)
![SIEM tutorial image](https://imgur.com/qkQD528.png)
![SIEM tutorial image](https://imgur.com/8SrrxHZ.png)

**Legacy custom-log instructions removed from the current workflow:**

The screenshots in this section show the old "MMA-Based" custom-log wizard. Do not use that path for a new deployment. MMA was retired on August 31, 2024. For current custom text-log collection, use Azure Monitor Agent with a Data Collection Rule and a supported custom-table destination. For standard Windows Security events, configure the Windows Security Events data source and validate records in the SecurityEvent table.

The original geolocation PowerShell script and its custom-table schema are not included in this repository. Therefore, the historical map cannot be reproduced from the committed files alone. Keep the screenshots as historical context, not as executable deployment instructions.

## Step 6: Review Windows Security Events with KQL

 Extract Raw Data from Log Files

![SIEM tutorial image](https://imgur.com/Ep6PyQN.png)

**Creating Custom Fields with Kusto Query Language (KQL):**

1. Begin by accessing your Log Analytics workspace.

2. To extract specific fields, use Kusto Query Language (KQL). The following fields should be extracted:
   - Longitude
   - Latitude
   - Country
   - Destination Host (Targeted Virtual Machine)
   - Username
   - Source Host (IP address attempting to log in)
   - State
   - Label (Country - IP address)
   - Timestamp Fields

3. Run the committed query in queries/failed-logons.kql. It reviews Event ID 4625 records in SecurityEvent; it does not reproduce the historical geolocation enrichment or map.

## Step 7: Set Up a Map in Microsoft Sentinel

![SIEM tutorial image](https://imgur.com/t3XuQpF.png)
![SIEM tutorial image](https://imgur.com/3Z6Li3d.png)
![SIEM tutorial image](https://imgur.com/LzN0pqM.png)

**Historical map workbook:** The original map depended on a geolocation-enriched custom table and a PowerShell enrichment script that are not present in this repository. The screenshots are retained as historical evidence only. To rebuild a map, first implement and validate an approved enrichment pipeline and its schema using AMA/DCR-supported ingestion; do not assume the old MMA custom-log steps still work.

**Creating a Map Workbook in Microsoft Sentinel:**

1. Start by entering "Microsoft Sentinel" to create a new workbook for the map.

2. In the Workbook section, click on "Add Workbook."

3. Next, select "Edit" and remove any default widgets if they're present.

4. Paste the provided query into the workbook.

5. Now, choose "Map" from the Visualization dropdown.

6. Edit the field names appropriately. For example, change "latitude" to "latitude_CF."

7. Modify the metric label to "Latitude" and the metric value to "Country."

8. Click "Apply" to display both the country and IP address.

9. Save the map and give it a name.

**Lab cleanup:** After completing the lab, go to "Resources" and delete the resources used in the lab.
