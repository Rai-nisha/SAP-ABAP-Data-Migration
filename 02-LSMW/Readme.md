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
