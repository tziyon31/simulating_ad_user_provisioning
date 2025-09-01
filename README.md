# 🖥️ Simulating Active Directory / Google Workspace User Provisioning

This mini-lab demonstrates a **basic simulation of user onboarding and offboarding** in an IT environment.  
The goal is to mimic the real-world workflows of **Active Directory (AD)** or **Google Workspace** administrators when handling new employees.

---

## 🔹 What this project shows
- ✅ **Onboarding**: Creating a new user account (`employee1`) on Windows.  
<img width="600" alt="User creation screenshot" src="https://github.com/user-attachments/assets/227a7889-7ebc-4e04-9955-e8f8f31c1846" />
- ✅ **Group assignment / role change**: Changing the account type (User → Administrator).  
<img width="1020" height="481" alt="image" src="https://github.com/user-attachments/assets/6414f0cb-bb8e-4a61-8b3f-6c81599e40ae" />

- ✅ **DNS Forwarder setup**: Configuring DNS to point to Google (8.8.8.8) to simulate AD DNS forwarders.
- <img width="561" height="137" alt="image" src="https://github.com/user-attachments/assets/e29bcc96-4105-450a-91ff-c756e471e8eb" />
 
- ✅ **Offboarding**: Removing the user account when the employee leaves.  
<img width="1010" height="465" alt="image" src="https://github.com/user-attachments/assets/01c4628a-45b9-4864-a2ed-0b029cda5344" />

---

<img width="600" alt="User creation screenshot" src="https://github.com/user-attachments/assets/227a7889-7ebc-4e04-9955-e8f8f31c1846" />

*(More screenshots available in the repo: user creation, DNS forwarder settings, offboarding)*

---

## 🔧 Why this matters
In real organizations:
- IT admins create and delete accounts daily for employees (AD / Google Workspace).  
- Groups and policies determine access and security.  
- DNS forwarders ensure internal networks can resolve both local and external domains.  

This project is a **lightweight demonstration** of those workflows, showing the **core logic** even without a full server or AD setup.

---


---

👔 **Keywords for ATS / Resume alignment:**  
`Active Directory`, `User Provisioning`, `Onboarding`, `Offboarding`, `DNS Forwarder`, `Google Workspace`, `MFA (conceptual)`.  
