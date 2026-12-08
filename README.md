# Install Autopsy and Analyze the Disk File and Folder Configuration
### NAME : Nandyala Malyadri Reddy
### REG NO : 212223100037

## AIM
To install **Autopsy** and use it to analyze the disk’s file and folder configuration for forensic investigation.

## REQUIREMENTS
- **Operating System**: Windows 10/11, macOS, or Linux
- **Tools**:  
  - [Autopsy Digital Forensics Platform](https://www.autopsy.com/)  
  - Optional: Sleuth Kit CLI tools for deeper analysis
- **Test Data**: Disk image file (`.dd`, `.img`, `.E01`)

## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Drive] --> B[Install Autopsy]
    B --> C[Create New Case in Autopsy]
    C --> D[Add Data Source: Disk Image]
    D --> E["Autopsy Modules Run: File System, Metadata, Keywords"]
    E --> F[File & Folder Structure View]
    F --> G[Export / Recover Files]
```
## DESIGN STEPS:
### Step 1:
Download Autopsy from the official website and install it on your system.

### Step 2:
Launch Autopsy and create a new case.

### Step 3:
Add your disk image or physical drive as the data source.

### Step 4:
Allow Autopsy to run its built-in ingest modules (file system analysis, hash lookup, keyword search, metadata extraction).

### Step 5:
View the file and folder hierarchy in the left-hand tree panel.

### Step 6:
Export or recover files if required for the investigation.

## PROGRAM(Windows)

1. Download Autopsy from autopsy.com.
2. Install and launch the application.
3. Select **New Case → Name your case → Choose case folder**.
4. Click Add **Data Source → Select Disk Image → Browse to file**.
5. Choose ingest modules (file system, metadata, hash lookup, keyword search).
6. Wait for processing to finish.
7. Explore file/folder structure in the navigation pane.
8.Export selected files for further examination.

## OUTPUT:
File and Folder Configuration Analysis Results
<img width="990" height="672" alt="Screenshot 2026-08-27 115222" src="https://github.com/user-attachments/assets/fb061be2-db8c-4859-b0fc-8df26b0391d7" />
<img width="1917" height="1198" alt="Screenshot 2026-08-27 115240" src="https://github.com/user-attachments/assets/d6ef006d-13e2-44b2-91c8-89fb563b74ee" />
<img width="1103" height="736" alt="Screenshot 2026-08-27 115314" src="https://github.com/user-attachments/assets/f0207324-6f4c-475b-8cee-18f09ea6e884" />
<img width="1287" height="841" alt="Screenshot 2026-08-27 115337" src="https://github.com/user-attachments/assets/3c77518a-a2d9-4e21-8418-ff2dc0e48295" />
<img width="1917" height="1192" alt="Screenshot 2026-08-27 115430" src="https://github.com/user-attachments/assets/1ac2e047-3bf6-48c7-bb28-c03678b7b466" />
<img width="1917" height="1198" alt="Screenshot 2026-08-27 115504" src="https://github.com/user-attachments/assets/7ebace40-92d9-4956-9f22-dafa963ff799" />
<img width="1908" height="1198" alt="Screenshot 2026-08-27 115522" src="https://github.com/user-attachments/assets/7623e0ea-7ab9-48f9-a16c-7496ef41b4d2" />
<img width="1917" height="1198" alt="Screenshot 2026-08-27 115554" src="https://github.com/user-attachments/assets/1fba3aff-c8ef-4f88-b3dd-fb4059e3bae4" />




## RESULT:
Autopsy was installed successfully and used to analyze disk, file, and folder configuration for forensic investigation.
