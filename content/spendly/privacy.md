---
title: "Privacy Policy"
slug: "privacy"
weight: 4
prev: "/spendly/changelog/"
next: false
---

**Effective Date:** December 31, 2026

This Privacy Policy ("Policy") governs the collection, use, and disclosure of information by Spendly (the "Application", "App", "we", "us", or "our"). By installing, accessing, or using the Application, you ("User", "you", or "your") acknowledge that you have read, understood, and agree to be bound by the terms of this Policy.

Spendly keeps your financial records on your device. We do not collect or store your financial data on our servers. The Application uses the network for the device and app check described in Section 1.2.

### 1. Information We Do Not Collect

**1.1. Personal Financial Data**
The Application does not collect, transmit, store, or sell any personally identifiable information or financial data to any external servers, third parties, or cloud services. All transaction records, expense entries, income data, budget configurations, account details, and category information entered by the User remain stored exclusively on the User's device in local internal storage.

**1.2. Network Use: Device and App Check**
When it starts, the Application uses the Google Play Integrity API to check that the device and the installed copy of the Application are genuine. For this check, an integrity token issued by Google and the Application's package name are sent to a verification server operated for the Application. The request does not include your transactions, accounts, budgets, receipts, or SMS messages. As with any network request, the server and Google can see your IP address.

**1.3. On-Device Processing**
The Application may employ on-device artificial intelligence (AI) and machine learning models to provide features including, but not limited to, automatic transaction categorization, spending pattern analysis, and financial insights. All such processing occurs locally on the User's device. No data is transmitted to external servers for processing, model training, or analytical purposes. The AI model is provided by Android on supported devices and may need to be downloaded by the device.

### 2. Third-Party Services and Distribution

**2.1. Google Play Store**
The Application is distributed through the Google Play Store, a platform operated by Google LLC. Google Play Services may collect certain aggregate, anonymized telemetry data, including but not limited to: application crash reports, installation metrics, device specifications, and operating system versions. Such data collection is governed exclusively by Google's Privacy Policy and is not controlled by or accessible to the Application developers. This telemetry data is not correlated with, derived from, or linked to any User financial data entered within the Application.

**2.2. Third-Party Privacy Policies**
Users are advised to review the privacy policies of third-party services:
* [Google Play Services Privacy Policy](https://policies.google.com/privacy)

### 3. Device Permissions

To deliver functionality, the Application requests certain device permissions. All permissions are utilized exclusively for the stated purposes and do not result in data transmission off-device:

**3.1. SMS (Read SMS Messages)**
* **Permission:** `android.permission.READ_SMS` and `android.permission.RECEIVE_SMS`
* **Purpose:** To enable automatic detection and parsing of transactional SMS messages received from Indian financial institutions, including banks and Unified Payments Interface (UPI) service providers.
* **Data Processing:** SMS content is processed locally on-device to extract transaction details (amount, merchant, date/time). Messages are read only while the **Read bank SMS** setting is on or when you start a scan of older messages. The Application keeps the text of bank transaction messages that transactions came from on your device, and includes it in backup files you export. No SMS message content is transmitted to us or our servers.
* **User Control:** This permission can be revoked at any time through device settings. Revoking this permission will disable automatic SMS transaction detection.

**3.2. Camera**
* **Permission:** `android.permission.CAMERA`
* **Purpose:** To enable capturing receipt images for attachment to transactions.
* **Data Processing:** Captured images are stored locally on the device. Temporary camera photos in the Application's cache are removed once they are no longer needed. No images are transmitted to external servers.
* **User Control:** This permission is requested only when the receipt capture feature is used and can be revoked through device settings.

**3.3. Notifications**
* **Permission:** `android.permission.POST_NOTIFICATIONS`
* **Purpose:** To deliver local notifications for budget alerts, transactions added from bank SMS, and the progress of scans, backups, and restores.
* **Data Processing:** All notifications are generated locally by the Application. No notification content is transmitted to or generated by external servers.
* **User Control:** This permission can be managed through device settings.

**3.4. Files**
* **Permission:** No storage permission is requested. You choose files with the system file picker.
* **Purpose:** To export and import your data as a backup file, and to attach receipt files to transactions.
* **Data Processing:** All file operations occur on your device. A backup file is readable by anyone who has it unless you give it a password when you export it. The password is not stored, and a forgotten one cannot be recovered. A file you save to a cloud storage provider is handled under that provider's policy.

**3.5. Network Access**
* **Permission:** `android.permission.INTERNET` and `android.permission.ACCESS_NETWORK_STATE`
* **Purpose:** The device and app check in Section 1.2.

### 4. Data Retention and Deletion

**4.1. No Server-Side Storage**
As we do not store your financial data on our servers, we do not have access to it, nor the ability to delete it remotely.

**4.2. User Control**
Users maintain complete control over all data generated within the Application:
* **Retention:** Data persists on the User's device for the duration of the Application installation and includes all transaction records, accounts, budgets, categories, receipts, and settings.
* **Deletion:** Uninstalling the Application or clearing application data through device settings deletes the data stored on the device. It does not delete files you exported, or copies held in your Google backup.
* **Android Backup:** On Android 9 and newer, your device may include the Application's data in your Google backup, only when that backup is encrypted with your screen lock, and in a transfer to a new device. This is controlled by your device settings and governed by Google's Privacy Policy.
* **Backup Responsibility:** Users are solely responsible for creating and maintaining backups of their data prior to deletion. We recommend utilizing the Application's export functionality to create periodic backups.

### 5. Children's Privacy

The Application does not knowingly collect personally identifiable information from individuals under the age of thirteen (13) years. Given that the Application operates entirely offline and does not transmit data to external servers, it does not collect personal information from users of any age. The Application is not directed toward children and is designed for adult users managing personal finances.

### 6. Data Security

We implement reasonable security measures to protect locally stored data:
* Financial data is kept in the Application's private storage on your device.
* An exported backup file can optionally be encrypted with a password that you choose.
* An optional App lock, using your fingerprint or screen lock, can be enabled to restrict access to the Application.
* Users are responsible for maintaining the physical security of their devices.

### 7. Modifications to This Policy

We reserve the right to modify, amend, or update this Privacy Policy at any time and for any reason. Material changes to this Policy will be communicated through:
* Updates to this page with a revised "Effective Date"
* In-application notifications (where applicable)
* Release notes accompanying Application updates

Continued use of the Application following the posting of changes constitutes acceptance of such changes. Users are advised to review this Policy periodically.

### 8. Governing Law and Jurisdiction

This Privacy Policy shall be governed by and construed in accordance with the laws of India. Any disputes arising from or relating to this Policy or the Application shall be subject to the exclusive jurisdiction of the courts located in India.

### 9. Contact Information

For questions, concerns, or requests regarding this Privacy Policy or data handling practices, please contact us at:

**Email:** privacy@lanthoor.dev

We will make reasonable efforts to respond to inquiries within thirty (30) days of receipt.
