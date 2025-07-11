:wave: Welcome to the LicenseDb-UI Wiki! This wiki provides a step-by-step guide on how to start using the application and it's available features. For instructions on how to contribute to the development of the project, follow this link - [Developer Documentation](https://github.com/fossology/LicenseDb-UI/wiki/Developer-Documentation)

## Table of Contents

- [Overview](#overview)
- [Access Levels](#access-levels)
- [Main Pages](#main-pages)
  - [Dashboard (Home Page)](#dashboard-home-page)
  - [User Page](#user-page)
  - [License Page](#license-page)
  - [Obligation Page](#obligation-page)
  - [Operations Page](#operations-page)
- [Settings Pages](#settings-pages)
  - [Dashboard Settings](#dashboard-settings)
  - [Obligation Settings](#obligation-settings)

## Overview

LicenseDb-UI is an open-source license management tool, which is intended to simplify license and obligation management for tools like [Fossology](https://github.com/fossology/fossology), as well as other tools that may be integrated in the future. The goal is to streamline the workflow for legal teams by providing a centralized interface, eliminating the need to log into and navigate multiple tools.

LicenseDb-UI provides features to create, edit, and manage licenses and obligations. 

Additionally, it supports importing and exporting these items in JSON format. 

Licenses (& obligations) can be imported from [FOSSology](https://github.com/fossology/fossology) and exported to both [FOSSology](https://github.com/fossology/fossology) and [SW360](https://github.com/eclipse-sw360/sw360). It is also possible to import and export items to and from other external sources.

## Access Levels

There are two access levels in LicenseDb-UI:

1. **Normal Users**:
   - Read-only access.
   - Cannot make changes to any items.
2. **Admin Users**:
   - Full access, including the ability to create, edit, and delete items.

## Main Pages

### Dashboard (Home Page)

- **Features:**
  - **Changelog List View**: Displays changes made to licenses and obligations.
    - The list can be filtered by changes made to "License" or "Obligation" 

     <img width="1236" height="626" alt="changeLog" src="https://github.com/user-attachments/assets/d041ff7e-8f7a-4108-8b16-4f305a2adf7b" />

    - Users can view an extended version of individual items in a modal, where differences are highlighted.

      <img width="1122" height="414" alt="changeLog-detail" src="https://github.com/user-attachments/assets/63093f23-0082-4560-b8db-28bbb9f15273" />

    - **Risk Level Pie Chart**: Shows the percentage of risk levels associated with all licenses.

### User Page

- **Access**: Admin-only.
- **Features:**
  - Lists all users in the system.
  - Create new users.

### License Page

Refer to this [link](https://spdx.org/licenses/) to know more about SPDX ids and expressions.

- **Unique Field**: shortname
- Displays a data table of all licenses.
- Provides column sorting and pagination. 
  
  <img width="1402" height="600" alt="licenseTable" src="https://github.com/user-attachments/assets/f6d50ede-b8cc-4151-a58d-8c53ac0bc76e" />

- **Detail View**: Clicking a license opens an update form. Only admins can edit licenses. 
  
  <img width="2101" height="466" alt="updateLicense" src="https://github.com/user-attachments/assets/502a8efe-bf48-4e51-b207-eafcdc1719f3" />

- **Search**: Global search by license short name.
- **Sorting**: Sortable columns for key fields.
- **Create New License**: Button to navigate to the create license page (admin-only).

### Create License Page

- **Features:**
  - Create new licenses.
  - Multiple obligations can be added to one license.
  
    <img width="2105" height="577" alt="createLicense" src="https://github.com/user-attachments/assets/8a6121f7-3ce8-47df-b846-1152334dedce" />

  - **Dynamic External Reference Fields**: Input fields from external sources that are not part of the standard format.


### Obligation Page

- **Unique Field**: topic
- **Structure**: Similar to the License Page with create and update functionalities.
- Create obligation page:
 
  <img width="1516" height="423" alt="createObligation" src="https://github.com/user-attachments/assets/1adafed7-1c9f-42e5-ab98-d0ba842d3a5d" />

- **Features**:
  - Global search by obligation topic.
  - No external YAML configuration is required for obligations.

### Operations Page

- **Access**: Admin-only.
- Available options in the operations page. 
  
  <img width="1034" height="71" alt="operation-buttons" src="https://github.com/user-attachments/assets/4f8f39bb-427b-4b18-a303-21df8d07bf0c" />

- **Features**:
  - Import and export licenses and obligations in JSON format.
  - Ensure JSON follows the standard format to avoid errors. 
  
    <img width="408" height="904" alt="licenseJson" src="https://github.com/user-attachments/assets/ed21e502-9252-4fa5-8fa8-a5306447d337" />


## Settings Pages

### Dashboard Settings

- **Features**:
  - Add new cards to the dashboard.
  - Generate pie charts with fields, their names, labels, and values.

### Obligation Settings

- **Features**:
  - Add or remove obligation types and classifications. 
    
    <img width="1289" height="509" alt="obliSettings" src="https://github.com/user-attachments/assets/8b855983-8cd8-46ae-8a70-5979ff42f481" />

  - Updated values appear in select options for the type and classification fields when creating or updating obligations.
  - For classification add color from the ColorPicker (color name has to be types in manually) 
    
    <img width="778" height="430" alt="colorPicker" src="https://github.com/user-attachments/assets/10519c95-e499-403e-9fae-02134a2d5abb" />
