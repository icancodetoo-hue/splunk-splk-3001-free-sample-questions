# Splunk Enterprise Security Certified Admin (SPLK-3001) Free Sample Questions

Prepare for the **Splunk Enterprise Security Certified Admin** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/splunk/splk-3001/).*

## Sample Questions

### Question 1

Which of the following are examples of sources for events in the endpoint security domain dashboards?

- A) REST API invocations
- B) Investigation final results status
- C) Workstations, notebooks, and point-of-sale systems
- D) Lifecycle auditing of incidents, from assignment to resolution

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Workstations, notebooks, and point-of-sale systems**
</details>

---

### Question 2

An administrator wants to ensure that none of the ES indexed data could be compromised through tampering.
What feature would satisfy this requirement?

- A) Index consistency
- B) Data integrity control
- C) Indexer acknowledgement
- D) Index access permissions

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Data integrity control**
</details>

---

### Question 3

Which columns in the Assets lookup are used to identify an asset in an event?

- A) src, dvc, dest
- B) cidr, port, netbios, saml
- C) ip, mac, dns, nt_host
- D) host, hostname, url, address

<details>
<summary>Click to reveal answer</summary>

**Answer: C) ip, mac, dns, nt_host**
</details>

---

### Question 4

When using distributed configuration management to create the Splunk_TA_ForIndexers package, which three files can be included?

- A) indexes.conf, props.conf, transforms.conf
- B) web.conf, props.conf, transforms.conf
- C) inputs.conf, props.conf, transforms.conf
- D) eventtypes.conf, indexes.conf, tags.conf

<details>
<summary>Click to reveal answer</summary>

**Answer: A) indexes.conf, props.conf, transforms.conf**
</details>

---

### Question 5

What can be exported from ES using the Content Management page?

- A) Only correlation searches, managed lookups, and glass tables
- B) Only correlation searches
- C) Any content type listed in the Content Management page
- D) Only correlation searches, glass tables, and workbench panels

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Any content type listed in the Content Management page**
</details>

---

### Question 6

How is it possible to specify an alternate location for accelerated storage?

- A) Use the tStatsHomePath setting in indexes.conf
- B) Update the Home Path setting in indexes.conf
- C) Use the tstatsHomePath setting in props.conf
- D) Configure storage optimization settings for the index

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Use the tStatsHomePath setting in indexes.conf**
</details>

---

### Question 7

What role should be assigned to a security team member who will be taking ownership of notable events in the incident review dashboard?

- A) ess_user
- B) ess_admin
- C) ess_analyst
- D) ess_reviewer

<details>
<summary>Click to reveal answer</summary>

**Answer: C) ess_analyst**
</details>

---

### Question 8

At what point in the ES installation process should Splunk_TA_ForIndexers.spl be deployed to the indexers?

- A) When adding apps to the deployment server
- B) Splunk_TA_ForIndexers.spl is installed first
- C) After installing ES on the search head(s) and running the distributed configuration management tool
- D) Splunk_TA_ForIndexers.spl is only installed on indexer cluster sites using the cluster master and the splunk apply cluster-bundle command

<details>
<summary>Click to reveal answer</summary>

**Answer: C) After installing ES on the search head(s) and running the distributed configuration management tool**
</details>

---

### Question 9

What should be used to map a non-standard field name to a CIM field name?

- A) Field alias
- B) Search time extraction
- C) Tag
- D) Eventtype

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Field alias**
</details>

---

### Question 10

What do threat gen searches produce?

- A) Threat correlation searches
- B) Threat intel in KV Store collections
- C) Events in the threat_activity index
- D) Threat notables in the notable index

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Events in the threat_activity index**
</details>

---

### Question 11

When installing Enterprise Security, what should be done after installing the add-ons necessary for normalizing data?

- A) Nothing, there are no additional steps for add-ons
- B) Configure the add-ons via the Content Management dashboard
- C) Disable the add-ons until they are ready to be used, then enable the add-ons
- D) Configure the add-ons according to their README or documentation

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Configure the add-ons according to their README or documentation**
</details>

---

### Question 12

What does the summariesonly=true option do for a correlation search?

- A) Searches only accelerated data
- B) Forwards summary indexes to the indexing tier
- C) Uses a default summary time range
- D) Searches summary indexes only

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Searches only accelerated data**
</details>

---

### Question 13

Where should an ES search head be installed?

- A) On a Splunk server with top level visibility
- B) On any Splunk server
- C) On a server with a new install of Splunk
- D) On a Splunk server running Splunk DB Connect

<details>
<summary>Click to reveal answer</summary>

**Answer: C) On a server with a new install of Splunk**
</details>

---

### Question 14

Which two fields combine to create the Urgency of a notable event?

- A) Priority and Severity
- B) Priority and Criticality
- C) Criticality and Severity
- D) Precedence and Time

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Priority and Severity**
</details>

---

### Question 15

How should an administrator add a new lookup through the ES app?

- A) Upload the lookup file in Settings -> Lookups -> Lookup Definitions
- B) Upload the lookup file in Settings -> Lookups -> Lookup table files
- C) Add the lookup file to /etc/apps/SplunkEnterpriseSecuritySuite/lookups
- D) Upload the lookup file using Configure -> Content Management -> Create New Content -> Managed Lookup

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Upload the lookup file using Configure -> Content Management -> Create New Content -> Managed Lookup**
</details>

---

### Question 16

Adaptive response action history is stored in which index?

- A) cim_modactions
- B) modular_history
- C) cim_adaptiveactions
- D) modular_action_history

<details>
<summary>Click to reveal answer</summary>

**Answer: A) cim_modactions**
</details>

---

### Question 17

Which of the following is a recommended pre-installation step?

- A) Install the latest Python distribution on the search head
- B) Download the latest version of KV Store from MongoDB.com.
- C) Configure search head forwarding
- D) Disable the default search app

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Configure search head forwarding**
</details>

---

### Question 18

Which of the following is part of tuning correlation searches for a new ES installation?

- A) Configuring correlation permissions
- B) Configuring correlation adaptive responses
- C) Configuring correlation notable event index
- D) Configuring correlation result storage

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Configuring correlation adaptive responses**
</details>

---

### Question 19

The option to create a Short ID for a notable event is located where?

- A) The Additional Fields
- B) The Event Details
- C) The Contributing Events
- D) The Description

<details>
<summary>Click to reveal answer</summary>

**Answer: B) The Event Details**
</details>

---

### Question 20

Which column in the Asset or Identity list is combined with event security to make a notable event's urgency?

- A) VIP
- B) Priority
- C) Importance
- D) Criticality

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Priority**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch SPLK-3001 Practice Simulator**](https://mockingowl.com/exams/splunk/splk-3001/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full SPLK-3001 Exam**](https://mockingowl.com/exams/splunk/splk-3001/)

---

*SPLK-3001 practice test, Splunk ES admin, SPLK-3001 exam, Splunk enterprise security, Splunk ES certification, Splunk security admin*
