# Sahal-Give – Admin Guide for Initiatives Setup         
**Overview**          

Sahal-Give enables organizations to receive donations and manage different types of initiatives on the platform.

**There are three main initiative types:**

* Intention-Based Organizations (e.g., Zakat, Waqf, Sadaqah, etc.)

* Projects

* Campaigns

This document explains the purpose of each initiative type, how they function, and what is required from the Admin side to successfully configure and publish them on the platform.         

**Note:** This document focuses on functional requirements and operational flow only. API and response details are intentionally excluded. 

## Add Organizations.  

**Admin Requirements**

* To make an organization live, Admin must:

**Add organization profile details:**

* **Name**

* **Description**

* **Logo**

* **contactEmail**

* **link**

* **logoUrl**  

### 1. Intention-Based Organizations.  
 **Purpose**

Intention-based organizations allow donors to contribute funds under specific Islamic giving categories such as:

* Zakat

* Waqf

* Sadaqah

* Zakat al-Fitr

* Fidya / Kaffarah

* Udhiya / Aqeeqa

* **walletAddresses:** At least one wallet address is required for each donation type through which funds will be received (EVM, SVM, and BTC).   

These intentions define the religious classification of the donation and ensure proper fund allocation and Shariah compliance.

**Admin Requirements**

To publish a organization donation types, Admin must:

* Link the organization donation types to an existing organization or create a new organization.

* To add a new organization, provide the details mentioned above.

* **orgDonationTypes**(e.g., Zakat, Waqf, Sadaqah, etc.). At least one wallet address is required for each donation type through which funds will be received (EVM, SVM, and BTC)

### 2. Projects. 
**Purpose**

Projects represent specific, focused initiatives under an organization.
Example: Building a water well, funding education for a village, hospital equipment purchase, etc.

Projects are usually goal-based and may have a target amount.  

**Admin Requirements**

To publish a project, Admin must:

* Link the project to an existing organization or create a new organization.

* To add a new organization, provide the details mentioned above.

**Add project details:**

* **slug**

* **Title**

* **conciseDescription**

* **Description**

* **goalAmountUsd**

* **startAt**

* **endAt**

* **link**

* **coverImage**

* **media:** (images and videos)

* **documents:** (pdf document)

* **fundsBreakdown:** What percentage of the funds will be allocated to categories such as labor, materials, and other expenses?  

* **walletAddresses:** At least one wallet address must be provided for each project to receive funds (EVM, SVM, and BTC).   

* **fundingInitiativeTypes:** Donation types like zakat, waqf, etc...

### 3. Campaigns
**Purpose**

Campaigns are time-based or promotional fundraising efforts.
They are typically seasonal or event-driven (e.g., Ramadan Campaign, Emergency Relief Drive).  
Admin Requirements

To publish a campaign, Admin must:

* Link the project to an existing organization or create a new organization.

* To add a new organization, provide the details mentioned above.

**Add campaign details:**.  

* **slug**

* **Title**

* **conciseDescription**

* **Description**

* **goalAmountUsd**

* **startAt**

* **endAt**

* **link**

* **coverImage**

* **media:** (images and videos)

* **documents:** (pdf document)

* **fundsBreakdown:** What percentage of the funds will be allocated to categories such as labor, materials, and other expenses?  

* **walletAddresses:** At least one wallet address must be provided for each campaign to receive funds (EVM, SVM, and BTC).   

* **fundingInitiativeTypes:** Donation types like zakat, waqf, etc...
