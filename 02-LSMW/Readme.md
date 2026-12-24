# 📘 LSMW (Legacy System Migration Workbench)

## 📌 1. Introduction to LSMW

**LSMW (Legacy System Migration Workbench)** is a standard SAP tool used to transfer data from non-SAP (legacy) systems or external files into an SAP system.

It helps migrate large amounts of data into SAP with comparatively less manual effort and coding.

### 🔹 Key Features

1. LSMW is used for migrating data from legacy systems to SAP.
2. It is commonly used for Master Data Migration, such as Material Master, Customer Master and Vendor Master.
3. It requires comparatively less coding because SAP provides predefined migration methods.
4. It is commonly used by both Functional and Technical SAP Consultants.
5. LSMW projects can be exported and imported between SAP systems.

### 🔹 Transaction Code

```abap
LSMW
```

---

## 📌 2. Difference Between BDC and LSMW

Both BDC and LSMW are used for data migration in SAP, but they differ in their implementation and usage.

| BDC | LSMW |
|---|---|
| Batch Data Communication | Legacy System Migration Workbench |
| Primarily a technical approach. | A structured data migration tool. |
| Requires ABAP programming. | Requires comparatively less coding. |
| Uses Batch Input Session or Call Transaction. | Supports four predefined migration methods. |
| Commonly handled by ABAP developers. | Commonly used by Functional and Technical Consultants. |
| Suitable for screen-based data processing. | Suitable for structured legacy data migration. |

🔍 **Key Difference:**

LSMW provides a structured migration process with predefined methods and requires comparatively less programming, whereas BDC generally requires ABAP coding to process data through SAP screens.

---

## 📌 3. LSMW Project Structure

LSMW follows a hierarchical structure consisting of three main components:

1. Project
2. Subproject
3. Object

### 🔹 3.1 Project

A project represents the highest-level organizational unit in LSMW.

- It specifies the name of the data migration project.
- Multiple subprojects can be assigned to a single project.

### 🔹 3.2 Subproject

A subproject is created under a project to organize related migration activities.

- A project can contain multiple subprojects.
- A subproject can contain multiple objects.

### 🔹 3.3 Object

An object represents a specific business object or data migration activity.

Examples:
- Material Master
- Customer Master
- Vendor Master

Each object is assigned to a subproject.

### 🔹 Example of LSMW Project Structure

**Project: DATAMIGRATION**

| Project | Subproject | Object |
|---|---|---|
| DATAMIGRATION | MATERIALS | MATCREATE |
| DATAMIGRATION | MATERIALS | MATCHANGE |
| DATAMIGRATION | CLIENT | CLNTCREATE |
| DATAMIGRATION | CLIENT | CLNTCHANGE |

🔍 **Understanding the Structure:**

- **Project:** DATAMIGRATION – Main data migration project.
- **Subproject:** MATERIALS – Contains material-related migration activities.
- **Object:** MATCREATE – Used for material creation.

Similarly, MATCHANGE can be used for material changes.

---

## 📌 4. LSMW Migration Methods

LSMW supports four major data migration methods.

### 🔹 4.1 Direct Input

Direct Input transfers data into SAP using predefined SAP input programs.

- Does not simulate screen-by-screen processing.
- Generally faster than Batch Input.
- Suitable for supported SAP objects.

### 🔹 4.2 Batch Input Recording

Batch Input Recording records the steps performed by a user in SAP transaction screens.

- Records screen fields and user interactions.
- Uses the Batch Input mechanism.
- Similar to BDC processing.
- Useful when a suitable standard input program or API is not used.

### 🔹 4.3 Business Object Method (BAPI)

BAPI stands for **Business Application Programming Interface**.

It uses SAP-provided business interfaces to transfer data into SAP.

- Uses standard SAP business APIs.
- Supports business validations.
- Helps maintain data consistency.
- Does not require screen-based processing.

### 🔹 4.4 IDoc (Intermediate Document)

IDoc stands for **Intermediate Document**.

It is a standard SAP format used for exchanging data between SAP and external systems.

- Supports data exchange between SAP and non-SAP systems.
- Commonly used in integration scenarios.
- Supports asynchronous data processing.
- Uses predefined message types and IDoc structures.

### 🔹 Comparison of LSMW Methods

| Method | Main Purpose |
|---|---|
| Direct Input | Direct data transfer using standard SAP programs |
| Batch Input Recording | Data transfer through recorded SAP screens |
| BAPI | Data transfer using SAP business APIs |
| IDoc | Data exchange between SAP and external systems |

---

# 💻 5. Practical: Material Master Data Migration Using LSMW

## 📌 5.1 Objective

Migrate Material Master data from a legacy text file into SAP using LSMW with the Batch Input Recording method.

### 🔹 Basic Workflow

```text
Legacy Data (Text File)
          |
          v
         LSMW
          |
          v
   BDC Recording
          |
          v
    SAP Transaction
        (MM01)
          |
          v
     SAP Database
      (MARA, MAKT)
```

### 🔹 Practical Details

| Parameter | Details |
|---|---|
| SAP Tool | LSMW |
| Transaction Code | LSMW |
| Migration Object | Material Master |
| Migration Method | Batch Input Recording |
| SAP Transaction | MM01 |
| Source File | Legacy Text File |
| Records Migrated | 5 |
| Verification Tables | MARA, MAKT |

---

## 📌 5.2 Step-by-Step Implementation

### 🔹 Step 1: Create LSMW Project

1. Execute transaction code `LSMW`.
2. Click on the **Create Entry** button.
3. Enter the project name and description.
4. Enter the subproject name and description.
5. Enter the object name and description.
6. Click Enter and continue.

**Project Structure Used:**

| Field | Name | Description |
|---|---|---|
| Project | LSMW_PROJ_01 | Material Master Data Migration |
| Subproject | MATUPLOAD | Upload Material |
| Object | MATCREATE | Creation of Material |

### 🔹 Step 2: Define Object Attributes

1. Select the first process step: **Define Object Attributes**.
2. Click Execute and switch to Change Mode.
3. Select the Batch Input Recording method.
4. Open Recordings Overview.
5. Click Create Recording.
6. Enter the recording name and description.

**Recording Details:**

| Field | Value |
|---|---|
| Recording Name | MM01_REC01 |
| Description | MM01 recording for LSMW |
| Transaction Code | MM01 |

7. Enter transaction code `MM01`.
8. Record the material creation process just as in BDC.
9. Identify the fields that receive data from the legacy file.
10. Save the recording.
11. Go back to Define Object Attributes.
12. Assign the recording `MM01_REC01` to the object.
13. Save.

🔍 After selecting the Batch Input Recording method, LSMW displays only the process steps applicable to that method.

### 🔹 Step 3: Define Source Structures

A source structure represents the structure of the legacy data.

1. Select **Define Source Structures**.
2. Click Execute and switch to Change Mode.
3. Click Create Structure.
4. Enter the source structure name and description.
5. Save the structure.

**Source Structure Details:**

| Field | Value |
|---|---|
| Source Structure | SOURCE_STR_01 |
| Description | Source structure for material |

### 🔹 Step 4: Define Source Fields

In this step, we define the fields or columns available in the legacy data.

1. Select **Define Source Fields**.
2. Execute the step and switch to Change Mode.
3. Create the corresponding structure using transaction code `SE11`.
4. Save and activate the structure.
5. Select the source structure.
6. Navigate to Source Fields.
7. Click Copy Fields.
8. Select **Copy from Data Repository**.
9. Enter the structure name.
10. Confirm and save.

**Source Fields Used:**

| Field | Description |
|---|---|
| MATNR | Material Number |
| MBRSH | Industry |
| MTART | Material Type |
| MAKTX | Material Description |
| MEINS | Base Unit of Measure |

### 🔹 Step 5: Define Structure Relations

This step establishes the relationship between the source structure and the recording structure.

1. Select **Define Structure Relations**.
2. Execute the step.
3. Switch to Change Mode.
4. Verify the structure relationship.

🔍 Since this practical contains only one source structure, SAP automatically proposes the relationship.

**Note:** If multiple source structures are used, their relationships must be assigned appropriately.

### 🔹 Step 6: Define Field Mapping and Conversion Rules

This step maps the source fields to the corresponding fields in the recording structure.

**Auto Field Mapping:**

1. Select **Define Field Mapping and Conversion Rules**.
2. Navigate to Extras.
3. Select Auto-field Mapping.
4. Confirm the Auto-field Mapping settings.
5. Verify the proposed target fields.
6. Click Accept Proposal.
7. Confirm when the auto-field mapping is complete.
8. Save the mapping.

**Manual Field Mapping:**

For individual field mapping:

1. Select the required target field.
2. Click the Source Field button.
3. Select the corresponding source field.
4. Confirm the assignment.

🔍 Field mapping ensures that legacy data is transferred to the correct SAP fields.

### 🔹 Step 7: Define Fixed Values, Translations and User-Defined Routines

This step is used when additional conversion logic is required.

It supports:

- Fixed Values
- Translations
- User-Defined Routines

In this practical, no additional fixed values, translations or user-defined routines are required.

### 🔹 Step 8: Specify Files

This step specifies the legacy file containing the source data.

1. Select **Specify Files**.
2. Execute the step and switch to Change Mode.
3. Double-click Legacy Data on the PC (Frontend).
4. Select the legacy text file using F4 help.
5. Enter the file description.
6. Select Tabulator as the delimiter.
7. Configure the file structure.
8. Save the settings.

**Important File Settings:**

- Delimiter: Tabulator.
- File Type: Record End Marker (Text File).
- Code Page: ASCII.
- Field Names at Start of File: Not selected in this practical.

🔍 If the first row contains column headings, select the Field Names at Start of File checkbox. Otherwise, SAP considers the first row as data.

### 🔹 Step 9: Assign Files

This step assigns the legacy data file to the source structure.

1. Select **Assign Files**.
2. Execute the step.
3. Verify the file assignment.

Since this practical contains only one source structure and one file, SAP automatically assigns the file.

**Note:** If multiple source structures or files exist, assign each file to the appropriate source structure.

### 🔹 Step 10: Read Data

This step reads the records from the legacy file.

1. Select **Read Data**.
2. Execute the step.
3. Confirm the file access request if prompted.
4. Verify the reading status.

In this practical, SAP successfully reads **5 material records**.

**Display Read Data:**

1. Go back to the LSMW process steps.
2. Select Display Read Data.
3. Execute the step.
4. Verify the imported records.
5. Open individual records to check field values.

### 🔹 Step 11: Convert Data

This step converts the source data into the format required by the Batch Input Recording.

1. Select **Convert Data**.
2. Execute the step.
3. Verify the conversion status.

**Display Converted Data:**

1. Go back to the process steps.
2. Select Display Converted Data.
3. Execute the step.
4. Open individual records.
5. Verify the converted field values.

🔍 Reading and conversion problems can be analyzed using the respective display steps.

#### ⚠️ Important: LSMW Application Server Files

During Read Data and Convert Data, SAP generates files on the application server.

| Process | Generated File |
|---|---|
| Read Data | `.lsmw.read` |
| Convert Data | `.lsmw.conv` |

**File Naming Convention:**

```text
[Project]_[Subproject]_[Object].lsmw.read
```

```text
[Project]_[Subproject]_[Object].lsmw.conv
```

For this practical:

```text
LSMW_PROJ_01_MATUPLOAD_MATCREATE.lsmw.read
```

```text
LSMW_PROJ_01_MATUPLOAD_MATCREATE.lsmw.conv
```

**How to Check These Files:**

1. Execute transaction code `AL11`.
2. Open the `DIR_HOME` directory.
3. Locate the generated Read and Conversion files.

### 🔹 Step 12: Create Batch Input Session

This step creates a Batch Input Session using the converted data.

1. Select **Create Batch Input Session**.
2. Execute the step.
3. Verify the session details.
4. Select the **Keep batch input folder(s)** checkbox if you want to retain the session after processing.
5. Execute the step.

In this practical, SAP successfully creates:

- 1 Batch Input Session.
- 5 Transactions.

🔍 The session name is based on the object name defined during LSMW project creation.

### 🔹 Step 13: Run Batch Input Session

This step processes the created Batch Input Session.

1. Select **Run Batch Input Session**.
2. Execute the step.
3. SAP navigates to transaction code `SM35`.
4. Select the created session.
5. Click Process.
6. Select the required processing mode.
7. Execute the session.
8. Check the processing log.

**Transaction Code:**

```abap
SM35
```

🔍 If Keep batch input folder(s) was selected, the session remains available after processing.

### 🔹 Step 14: Verify Migrated Data

After processing the Batch Input Session, verify whether the material records have been successfully created in SAP.

Use the following tables:

| Table | Description |
|---|---|
| MARA | General Material Data |
| MAKT | Material Descriptions |

**Verification Process:**

1. Execute transaction code `SE11`.
2. Display table `MARA` and verify the material records.
3. Display table `MAKT` and verify the material descriptions.
4. Check whether all 5 records have been successfully migrated.

<escape>🎯</escape> **Result:** Material Master data migration is successfully demonstrated using LSMW with Batch Input Recording.

---

## 📌 6. Important Transaction Codes

| T-Code | Description |
|---|---|
| LSMW | Legacy System Migration Workbench |
| MM01 | Create Material |
| SE11 | ABAP Dictionary |
| SM35 | Batch Input Session |
| AL11 | SAP Application Server Directories |

---

## 📌 7. Important Tables

| Table | Description |
|---|---|
| MARA | General Material Data |
| MAKT | Material Descriptions |

---

## 🔑 8. Key Takeaways

1. LSMW is a standard SAP tool used for legacy data migration.
2. Transaction code: `LSMW`.
3. LSMW is commonly used for Master Data Migration.
4. LSMW follows the hierarchy: Project → Subproject → Object.
5. It supports four major migration methods: Direct Input, Batch Input Recording, BAPI and IDoc.
6. Batch Input Recording works similarly to BDC.
7. Field mapping connects source fields with recording fields.
8. Read Data and Convert Data help prepare legacy data for migration.
9. Transaction code `SM35` is used to process Batch Input Sessions.
10. MARA and MAKT are important tables for verifying Material Master data.

---

## 📌 9. Important Interview Questions

**Q1. What is LSMW in SAP?**

LSMW stands for Legacy System Migration Workbench. It is a standard SAP tool used to migrate data from legacy systems or external files into SAP.

**Q2. What is the transaction code for LSMW?**

`LSMW`

**Q3. What are the four methods supported by LSMW?**

1. Direct Input
2. Batch Input Recording
3. Business Object Method (BAPI)
4. IDoc

**Q4. What is the difference between BDC and LSMW?**

BDC is primarily a technical data migration approach that requires ABAP programming, whereas LSMW provides a structured migration framework with predefined methods and comparatively less coding.

**Q5. Explain Project, Subproject and Object in LSMW.**

- Project: Main data migration project.
- Subproject: Logical grouping of related migration activities.
- Object: Specific business object or migration activity.

**Q6. What is Batch Input Recording in LSMW?**

Batch Input Recording records the steps performed in an SAP transaction and uses that recording to process legacy data through SAP screens.

**Q7. What is the purpose of Read Data and Convert Data?**

- Read Data: Reads the records from the legacy source file.
- Convert Data: Converts the source records into the format required by the selected migration method.

**Q8. What is the use of transaction code SM35?**

SM35 is used to process and monitor Batch Input Sessions.

**Q9. Which tables are used to verify Material Master data?**

- MARA – General Material Data.
- MAKT – Material Descriptions.

**Q10. What is the purpose of transaction code AL11 in LSMW?**

AL11 is used to access application server directories and check generated LSMW files.

---

## 📚 10. Practical Reference

The complete practical implementation, including SAP GUI screenshots and step-by-step instructions, is available in the accompanying PDF.

**File:** `LSMW.pdf`

**Practical Covered:** Material Master Data Migration using LSMW with Batch Input Recording (MM01).

---

## ⚠️ Important Note

LSMW is a traditional data migration tool commonly associated with SAP ECC. For newer SAP S/4HANA implementations, also learn the SAP S/4HANA Migration Cockpit and its migration approaches.

---

📘 **Learning Goal:** Understand the fundamentals of LSMW, its migration methods, project structure and practical implementation of Material Master data migration in SAP.


---


<div align="center">

# 📘 SAP LSMW
### Legacy System Migration Workbench

**A Complete Learning Guide with Practical Implementation**

Learn how to migrate legacy data into SAP using LSMW,
including migration methods, project configuration,
field mapping, batch input processing, and data verification.

![SAP](https://img.shields.io/badge/SAP-ECC-0FAAFF?style=for-the-badge)
![ABAP](https://img.shields.io/badge/ABAP-Development-005B9F?style=for-the-badge)
![LSMW](https://img.shields.io/badge/LSMW-Data_Migration-orange?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-green?style=for-the-badge)

---

**SAP ABAP Learning Journey | Data Migration | Hands-on Practice**

</div>

## 📑 Table of Contents

1. [Introduction](#-1-introduction-to-lsmw)
2. [BDC vs LSMW](#-2-bdc-vs-lsmw)
3. [LSMW Project Structure](#-3-lsmw-project-structure)
4. [LSMW Migration Methods](#-4-lsmw-migration-methods)
5. [Practical Implementation](#-5-practical-implementation)
6. [Important Transaction Codes](#-6-important-transaction-codes)
7. [Important SAP Tables](#-7-important-sap-tables)
8. [Key Takeaways](#-8-key-takeaways)
9. [Interview Questions](#-9-interview-questions)
10. [Practical Reference](#-10-practical-reference)

---

## 📌 1. Introduction to LSMW

**LSMW (Legacy System Migration Workbench)** is a standard
SAP tool used to transfer data from legacy systems or
external files into SAP.

It providesively less custom coding.
- ✅ Used by Functional and Technical SAP Consultants.
- ✅ Supports project export and import.

### Common Migration Objects

| Business Object | Description |
|:---|:---|
| Material Master | Material-related information |
| Customer Master | Customer information |
| Vendor Master | Vendor information |

> [!NOTE]
> **Transaction Code:** `LSMW`

---

## 🔄 2. BDC vs LSMW

Both BDC and LSMW are used for transferring data into SAP,
but they differ in their implementation.

| Feature | BDC | LSMW |
|:---|:---|:---|
| Full Form | Batch Data Communication | Legacy System Migration Workbench |
| Approach | Technical programming technique | Structured migration tool |
| Coding | Generally requires ABAP | Comparatively less coding |
| Processing | Call Transaction / Batch Input Session | Multiple migration methods |
| Primary Users | ABAP Developers | Functional & Technical Consultants |
| Main Purpose | Screen-based data processing | Legacy data migration |

> [!IMPORTANT]
> **Key Difference**
>
> BDC is primarily an ABAP-based screen processing technique,
> whereas LSMW provides a structured migration framework
> that can use BDC and other migration methods.

---

## 🏗️ 3. LSMW Project Structure

LSMW organizes migration activities using three levels:

**Project → Subproject → Object**

### Structure Example

```mermaid
flowchart TD
    A["📁 DATAMIGRATION"]
    A --> B["📂 MATERIALS"]
    A --> C["📂 CLIENT"]
    B --> D["MATCREATE"]
    B --> E["MATCHANGE"]
    C --> F["CLNTCREATE"]
    C --> G["CLNTCHANGE"]

    style A fill:#005B9F,color:#fff
    style B fill:#0FAAFF,color:#fff
    style C fill:#0FAAFF,color:#fff
```

### Components

| Component | Description |
|:---|:---|
| Project | Main migration project |
| Subproject | Logical grouping of migration activities |
| Object | Specific migration task |

### Example

| Project | Subproject | Object |
|:---|:---|:---|
| DATAMIGRATION | MATERIALS | MATCREATE |
| DATAMIGRATION | MATERIALS | MATCHANGE |
| DATAMIGRATION | CLIENT | CLNTCREATE |
| DATAMIGRATION | CLIENT | CLNTCHANGE |

---

## ⚙️ 4. LSMW Migration Methods

LSMW supports four major migration methods.

| Method | Description |
|:---|:---|
| **Direct Input** | Uses predefined SAP input programs |
| **Batch Input Recording** | Processes data through recorded SAP screens |
| **BAPI** | Uses SAP business interfaces |
| **IDoc** | Transfers data using Intermediate Documents |

<details>
<summary><b>🔹 4.1 Direct Input</b></summary>

Direct Input transfers data using predefined SAP input programs.

**Features:**
- Avoids screen-by-screen processing.
- Generally faster than Batch Input.
- Suitable for supported SAP objects.

</details>

<details>
<summary><b>🔹 4.2 Batch Input Recording</b></summary>

Batch Input Recording captures user interactions
performed through SAP transaction screens.

**Features:**
- Records screen fields.
- Uses the Batch Input mechanism.
- Similar to BDC processing.
- Useful for screen-based migration scenarios.

</details>

<details>
<summary><b>🔹 4.3 BAPI</b></summary>

BAPI stands for **Business Application Programming Interface**.

**Features:**
- Uses standard SAP business interfaces.
- Supports business validations.
- Helps maintain data consistency.
- Avoids screen-based processing.

</details>

<details>
<summary><b>🔹 4.4 IDoc</b></summary>

IDoc stands for **Intermediate Document**.

**Features:**
- Supports SAP and non-SAP integration.
- Commonly used for asynchronous processing.
- Uses predefined message types and structures.

</details>

---

## 💻 5. Practical Implementation

### 🎯 Objective

Migrate **5 Material Master records** from a legacy
text file into SAP using:

**LSMW + Batch Input Recording + MM01**

### Migration Workflow

```mermaid
flowchart TD
    A["Legacy Text File"]
    B["LSMW"]
    C["Batch Input Recording"]
    D["SAP Transaction MM01"]
    E["Batch Input Session SM35"]
    F["SAP Material Master"]
    G["Verification: MARA / MAKT"]

    A --> B
    B --> C
    C --> E
    E --> D
    D --> F
    F --> G

    style A fill:#e3f2fd,color:#111
    style B fill:#005B9F,color:#fff
    style F fill:#2e7d32,color:#fff
    style G fill:#e8f5e9,color:#111
```

### Practical Overview

| Parameter | Details |
|:---|:---|
| SAP Tool | LSMW |
| Transaction Code | `LSMW` |
| Migration Object | Material Master |
| Migration Method | Batch Input Recording |
| SAP Transaction | `MM01` |
| Source File | Legacy Text File |
| Records Used | 5 |
| Verification Tables | `MARA`, `MAKT` |

---

### 🛠️ Step-by-Step Implementation

<details>
<summary><b>Step 1: Create LSMW Project</b></summary>

1. Execute transaction `LSMW`.
2. Click **Create Entry**.
3. Enter the project details.
4. Create the subproject.
5. Create the migration object.
6. Save the configuration.

| Field | Name | Description |
|:---|:---|:---|
| Project | LSMW_PROJ_01 | Material Master Data Migration |
| Subproject | MATUPLOAD | Upload Material |
| Object | MATCREATE | Creation of Material |

</details>

<details>
<summary><b>Step 2: Define Object Attributes</b></summary>

1. Select **Define Object Attributes**.
2. Switch to Change Mode.
3. Select **Batch Input Recording**.
4. Open **Recordings Overview**.
5. Create a new recording.
6. Enter transaction `MM01`.
7. Record the material creation process.
8. Save the recording.
9. Assign it to the migration object.

| Field | Value |
|:---|:---|
| Recording Name | MM01_REC01 |
| Description | MM01 recording for LSMW |
| Transaction | MM01 |

> [!NOTE]
> LSMW displays the process steps applicable
> to the selected migration method.

</details>

<details>
<summary><b>Step 3: Define Source Structures</b></summary>

1. Select **Define Source Structures**.
2. Switch to Change Mode.
3. Create a source structure.
4. Save the configuration.

| Field | Value |
|:---|:---|
| Source Structure | SOURCE_STR_01 |
| Description | Source structure for material |

</details>

<details>
<summary><b>Step 4: Define Source Fields</b></summary>

1. Select **Define Source Fields**.
2. Switch to Change Mode.
3. Create and activate a corresponding structure in `SE11`.
4. Select the LSMW source structure.
5. Choose **Copy Fields**.
6. Select **Copy from Data Repository**.
7. Enter the Dictionary structure name.
8. Confirm and save.

### Source Fields

| Field | Description |
|:---|:---|
| MATNR | Material Number |
| MBRSH | Industry Sector |
| MTART | Material Type |
| MAKTX | Material Description |
| MEINS | Base Unit of Measure |

</details>

<details>
<summary><b>Step 5: Define Structure Relations</b></summary>

1. Select **Define Structure Relations**.
2. Execute the step.
3. Switch to Change Mode.
4. Verify the proposed relationship.

> [!NOTE]
> For a single source structure, SAP normally
> proposes the structure relationship automatically.

</details>

<details>
<summary><b>Step 6: Define Field Mapping and Conversion Rules</b></summary>

### Automatic Mapping

1. Select **Define Field Mapping and Conversion Rules**.
2. Navigate to **Extras → Auto-field Mapping**.
3. Confirm the settings.
4. Review the proposed mappings.
5. Click **Accept Proposal**.
6. Save.

### Manual Mapping

1. Select the target field.
2. Click **Source Field**.
3. Select the corresponding source field.
4. Confirm the assignment.

> [!IMPORTANT]
> Always verify automatically generated field mappings.

</details>

<details>
<summary><b>Step 7: Define Fixed Values and Conversion Routines</b></summary>

This step supports:

- Fixed Values
- Translations
- User-Defined Routines

**Practical Status:** No additional conversion
routines were required.

</details>

<details>
<summary><b>Step 8: Specify Files</b></summary>

1. Select **Specify Files**.
2. Switch to Change Mode.
3. Select **Legacy Data on the PC (Frontend)**.
4. Browse for the source text file.
5. Enter the file description.
6. Configure the delimiter.
7. Save.

### File Configuration

| Setting | Value |
|:---|:---|
| Delimiter | Tabulator |
| File Type | Text File |
| Code Page | ASCII |
| Header Row | Not selected |

> [!WARNING]
> If the file contains column headings,
> enable **Field Names at Start of File**.

</details>

<details>
<summary><b>Step 9: Assign Files</b></summary>

1. Select **Assign Files**.
2. Execute the step.
3. Verify the file assignment.

With one source structure and one source file,
LSMW normally proposes the assignment automatically.

</details>

<details>
<summary><b>Step 10: Read Data</b></summary>

1. Select **Read Data**.
2. Execute.
3. Confirm file access if prompted.
4. Verify the reading status.

**Practical Result:** 5 source records read.

### Display Read Data

1. Select **Display Read Data**.
2. Execute.
3. Verify the imported records.
4. Inspect individual field values.

</details>

<details>
<summary><b>Step 11: Convert Data</b></summary>

1. Select **Convert Data**.
2. Execute.
3. Verify the conversion status.

### Display Converted Data

1. Select **Display Converted Data**.
2. Execute.
3. Open individual records.
4. Verify the converted values.

### Generated Files

| Process | File Extension |
|:---|:---|
| Read Data | `.lsmw.read` |
| Convert Data | `.lsmw.conv` |

Example file names:

`LSMW_PROJ_01_MATUPLOAD_MATCREATE.lsmw.read`

`LSMW_PROJ_01_MATUPLOAD_MATCREATE.lsmw.conv`

Application-server file paths and naming
can depend on system configuration.

Use transaction `AL11` to inspect accessible
application-server directories.

</details>

<details>
<summary><b>Step 12: Create Batch Input Session</b></summary>

1. Select **Create Batch Input Session**.
2. Execute.
3. Verify the session details.
4. Enable **Keep batch input folder(s)** if required.
5. Create the session.

### Practical Result

- **Batch Input Sessions:** 1
- **Transactions Created:** 5

</details>

<details>
<summary><b>Step 13: Run Batch Input Session</b></summary>

1. Select **Run Batch Input Session**.
2. Execute.
3. Open transaction `SM35`.
4. Select the created session.
5. Click **Process**.
6. Select the processing mode.
7. Execute.
8. Review the processing log.

> [!TIP]
> Use foreground processing when troubleshooting
> screen errors in a Batch Input Session.

</details>

<details>
<summary><b>Step 14: Verify Migrated Data</b></summary>

After processing the session:

1. Open `SE11`.
2. Display table `MARA`.
3. Verify the created material records.
4. Display table `MAKT`.
5. Verify material descriptions.
6. Confirm successful processing of all 5 records.

| Table | Purpose |
|:---|:---|
| MARA | General Material Data |
| MAKT | Material Descriptions |

> [!IMPORTANT]
> Successfully reading or converting five records
> does not automatically mean five materials were created.
> Confirm the SM35 processing log and the actual SAP records.

</details>

---

## 🧰 6. Important Transaction Codes

| T-Code | Description |
|:---:|:---|
| `LSMW` | Legacy System Migration Workbench |
| `MM01` | Create Material |
| `SE11` | ABAP Dictionary |
| `SM35` | Batch Input Session Management |
| `AL11` | SAP Application Server Directories |

---

## 🗃️ 7. Important SAP Tables

| Table | Description |
|:---:|:---|
| `MARA` | General Material Data |
| `MAKT` | Material Descriptions |

---

## 🔑 8. Key Takeaways

After completing this practical, you should understand:

- [x] Fundamentals of LSMW
- [x] Difference between BDC and LSMW
- [x] Project, Subproject, and Object hierarchy
- [x] Four LSMW migration methods
- [x] Batch Input Recording
- [x] Source structures and fields
- [x] Field mapping and conversion rules
- [x] Reading and converting legacy data
- [x] Batch Input Session processing
- [x] Material Master verification

---

## 🎯 9. Interview Questions

<details>
<summary><b>Q1. What is LSMW in SAP?</b></summary>

LSMW stands for Legacy System Migration Workbench.

It is a standard SAP tool used to migrate data
from legacy systems or external files into SAP.

</details>

<details>
<summary><b>Q2. What is the transaction code for LSMW?</b></summary>

`LSMW`

</details>

<details>
<summary><b>Q3. What are the four LSMW migration methods?</b></summary>

1. Direct Input
2. Batch Input Recording
3. BAPI
4. IDoc

</details>

<details>
<summary><b>Q4. What is the difference between BDC and LSMW?</b></summary>

BDC is an ABAP-based screen processing technique.

LSMW is a structured data migration tool that
supports multiple methods, including Batch Input Recording.

</details>

<details>
<summary><b>Q5. Explain Project, Subproject, and Object.</b></summary>

- **Project:** Main migration project.
- **Subproject:** Grouping of related migration activities.
- **Object:** Specific migration task.

</details>

<details>
<summary><b>Q6. What is Batch Input Recording?</b></summary>

Batch Input Recording captures transaction screen
interactions and uses them to process legacy data.

</details>

<details>
<summary><b>Q7. What is the purpose of Read Data and Convert Data?</b></summary>

**Read Data:** Reads records from the legacy file.

**Convert Data:** Converts source records into
the format required by the selected migration method.

</details>

<details>
<summary><b>Q8. What is the use of SM35?</b></summary>

`SM35` is used to process and monitor
Batch Input Sessions.

</details>

<details>
<summary><b>Q9. Which tables verify Material Master data?</b></summary>

- `MARA` – General Material Data
- `MAKT` – Material Descriptions

</details>

<details>
<summary><b>Q10. What is the purpose of AL11?</b></summary>

`AL11` allows users to inspect accessible
SAP application-server directories.

It can help locate generated LSMW files.

</details>

---

## 📚 10. Practical Reference

The accompanying PDF contains SAP GUI screenshots
and detailed practical implementation steps.

### 📄 Practical Documentation

**File:** `LSMW.pdf`

**Topic:** Material Master Data Migration using LSMW

**Method:** Batch Input Recording

**Transaction:** `MM01`

📥 ./LSMW.pdf

> [!NOTE]
> Ensure `LSMW.pdf` is available in the same
> repository directory as this README.

---

## ⚠️ Important Note: SAP S/4HANA

LSMW is a traditional data migration tool commonly
associated with SAP ECC.

For modern SAP S/4HANA implementations, learn:

- SAP S/4HANA Migration Cockpit
- Migration Objects
- Staging Tables
- Direct Transfer Migration

LSMW is not the recommended migration approach
for SAP S/4HANA.

---

<div align="center">

### 🎓 Learning Goal

**Understand SAP LSMW fundamentals and gain practical
knowledge of Material Master Data Migration.**

---

**Part of My SAP ABAP Learning Journey**

⭐ If you find this repository helpful, consider starring it!

</div>
