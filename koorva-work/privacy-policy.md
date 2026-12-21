# Privacy Policy

This privacy policy applies to the Koorva Work app for mobile devices, together with any related services operated by Kreasindo Cipta Teknologi (collectively, the "Application"). Kreasindo Cipta Teknologi is hereby referred to as the "Service Provider".

Koorva Work is a workplace application for organizations and their employees. It provides attendance (check-in and check-out with face verification and location), offline attendance, workspaces and tasks, forms, approvals and workflows, maps, dashboards, and notifications. The Application is intended for employees and other members of organizations that use Koorva Work. Accounts are created and managed by your organization; the Application does not offer public sign-up. The Application does not contain advertising or analytics SDKs.

**Who Is Responsible for Your Data**

Your organization (for example, your employer) decides which features of the Application are used and what data is entered into it, and it is responsible for the personal data it processes about you through the Application. The Service Provider operates the Application and its servers and processes that data on behalf of your organization. Some requests, such as correcting your employee records or deleting your account, are handled by your organization's administrator. If you are not sure who to contact, you can contact the Service Provider and it will forward your request to your organization where needed.

**Information Collection and Use**

The Application collects and processes the following information in order to provide its features:

*   Account information: your username, password (which is sent to the server over HTTPS for verification and is not stored on your device), name, email address, employee and organization details, roles, and profile photo, as provided by you or your organization.
*   Single sign-on: if your organization uses Microsoft sign-in, you sign in through Microsoft (Microsoft Entra ID). The Application receives your basic Microsoft profile (the "user.read" scope) to identify your account.
*   Device information: a device identifier, the device brand and model, the operating system and its version, the Application version, and a push notification token. This information is sent when you sign in and sign out, so that your organization can recognize and manage the devices used with your account, including revoking a device.
*   Attendance records: the date, time, and type of each check-in and check-out, the work location you select, your device's location at that moment, the face image captured during the face scan, the face match score, and the location integrity check result (see "Location" and "Face Verification").
*   Content you create or receive at work: tasks, comments, forms, attachments, approvals, and other records in your organization's workspaces.
*   Photos and files you choose: images you take with the camera or select from your device, for example as attachments or as your profile photo, are uploaded to the Application's servers.
*   Technical information: as with any internet service, the Application's servers receive your device's Internet Protocol address and the time and date of each request, and keep logs of activity in the Application, such as sign-ins and changes to records, for security and auditing.

This information is used to provide and secure the Application, to record and verify attendance for your organization, to send you work notifications, and to troubleshoot problems. It is not used for advertising, and it is not sold.

**Location**

The Application requests access to your device's precise and approximate location (ACCESS_FINE_LOCATION and ACCESS_COARSE_LOCATION). Location is read only while you are using the Application, at these moments:

*   When you check in or check out, your device's latitude and longitude are recorded with the attendance record, so that your organization can verify where attendance took place.
*   When you sign in, your location is used to determine your country. The coordinates are sent to the OpenStreetMap Nominatim service to look up the place name, and the country is sent to the Service Provider's server with the sign-in request. If location is not available, the country is estimated from your device's time zone instead.
*   When you open map features, such as setting a branch location, your position may be shown on the map.

To prevent attendance with a fake location, the Application checks, on your device, whether the location comes from a mock location provider, whether developer options are enabled, and whether the location accuracy or the speed of movement is abnormal. The result of this check is sent with the attendance record, and attendance may be refused if a fake location is detected.

The Application does not track your location in the background.

**Face Verification**

When your organization requires face verification for attendance, the Application uses the camera to scan your face:

*   Enrollment: you or your organization's administrator take an enrollment photo of your face, which is stored on the Application's servers and linked to your account. A copy is kept on your device, so that attendance can be verified without delay.
*   Liveness check: during a scan you are asked to perform random actions (such as blinking, turning your head, or smiling) to confirm that a real person is in front of the camera and not a photo.
*   Matching: the Application compares the scanned face with your enrollment photo. Face detection, the liveness check, and matching are performed on your device. The face image captured during the scan and the match score are then sent to the Application's servers with the attendance record, so that your organization can review it.

Face images are used only to verify your identity for attendance. They are not used for advertising, and they are not shared with third parties other than as described in this Privacy Policy. Face images may be considered biometric or sensitive personal data under applicable law; they are processed on behalf of your organization, which is responsible for any notice or consent required for this processing.

**Information Stored on Your Device**

The Application stores the following information on your device, in order to provide its features:

*   Your session, including an access token, your user profile, and your settings
*   The device identifier, and your enrollment face photo for face verification
*   Attendance records made while your device is offline, including the location and face image, until they are sent to the server when your device is online again
*   Cached data for faster loading

Android may include this information in your device backups, depending on your device's backup settings.

**Permissions**

The Application asks only for the permissions it needs:

*   Camera (CAMERA): to scan your face for attendance and enrollment, to scan QR codes and barcodes, and to take photos you choose to upload. QR codes and barcodes are read on your device using Google ML Kit.
*   Location (ACCESS_FINE_LOCATION and ACCESS_COARSE_LOCATION): to record the location of attendance and to show your position on maps, as described in "Location".
*   Notifications (POST_NOTIFICATIONS): to show work notifications, such as tasks, approvals, and reminders.
*   Internet (INTERNET): to communicate with the Application's servers.
*   Storage (WRITE_EXTERNAL_STORAGE, on Android 9 and earlier only): to save files you choose to download to the Downloads folder.

You can deny or revoke these permissions at any time in your device settings. Some features, such as attendance with face verification or location, will not work without the related permission.

**Cookies and tracking technologies**

The Application does not use advertising identifiers, advertising cookies, pixels, or analytics SDKs. The Application stores session and preference information on your device, as described in "Information Stored on Your Device", only to keep you signed in and to remember your settings.

**Your Rights**

Depending on the law that applies to you, including Indonesia's Personal Data Protection Law (Law No. 27 of 2022), you may have the right to access, correct, update, or delete your personal data, to restrict or object to its processing, to withdraw consent, and to obtain a copy of your data. Because your organization manages your account and the data in it, please send these requests to your organization's administrator first. You can also contact the Service Provider at kctapps@gmail.com, and the Service Provider will assist you and your organization in responding.

**Your California privacy rights (CCPA/CPRA)**

If you are a California resident, you have the right to know what personal information is collected, the right to delete personal information, the right to correct inaccurate personal information, the right to opt out of the sale or sharing of personal information, and the right to non-discrimination for exercising these rights. The Service Provider does not sell or share personal information for advertising through the Application. To exercise your CCPA/CPRA rights or ask questions about them, contact the Service Provider at kctapps@gmail.com.

**Third Party Access**

The Service Provider does not sell or rent your information. Information is shared only with your organization and with the following service providers, to the extent necessary to operate the Application:

*   Google Firebase Cloud Messaging, to deliver push notifications to your device. It receives the push notification token and the content of notifications.
*   Microsoft Entra ID, if your organization uses Microsoft sign-in, to authenticate you.
*   Google Maps Platform, to show maps and to look up addresses when you use map features. It receives map requests, including the locations or addresses shown or searched.
*   OpenStreetMap Nominatim, to determine the country of your location when you sign in. It receives your coordinates.
*   Google ML Kit, to read QR codes and barcodes on your device. The Google barcode scanner module may be downloaded by Google Play services and is governed by Google's privacy policy.

Each of these providers processes the information under its own privacy policy:

*   [Google Play Services](https://www.google.com/policies/privacy/)
*   [Firebase](https://firebase.google.com/support/privacy)
*   [Google Maps Platform](https://policies.google.com/privacy)
*   [Microsoft](https://privacy.microsoft.com/privacystatement)
*   [OpenStreetMap Foundation](https://osmfoundation.org/wiki/Privacy_Policy)

The Service Provider may disclose User Provided and Automatically Collected Information:

*   as required by law, such as to comply with a subpoena, or similar legal process;
*   when they believe in good faith that disclosure is necessary to protect their rights, protect your safety or the safety of others, investigate fraud, or respond to a government request;
*   with their trusted service providers who work on their behalf, do not have an independent use of the information they disclose to them, and have agreed to adhere to the rules set forth in this privacy statement.

**International Data Transfers**

Some of the service providers listed in "Third Party Access", such as Google, Microsoft, and the OpenStreetMap Foundation, may process information in countries outside your country of residence, which may have different data protection laws. Where required, the Service Provider relies on appropriate safeguards for such transfers in accordance with applicable law.

**Opt-Out Rights**

You can stop the Application from accessing your location or camera, or from showing notifications, by revoking the related permissions in your device settings. You can stop all collection of information by the Application by signing out and uninstalling it. Note that your organization may require some of this information, such as location and face verification for attendance, as part of your work; please contact your organization's administrator about those requirements.

**Data Retention Policy**

*   Account information, attendance records, face images, and work content: Retained on the Application's servers for as long as your account is active, and afterwards according to your organization's instructions and its legal obligations, such as employment and tax record-keeping requirements. When your organization stops using the Application or asks for deletion, this data is deleted within a reasonable time, unless longer retention is required by law.
*   Device information and push notification tokens: Retained while the device is registered to your account, and removed when the device is revoked or your account is deleted.
*   Server logs and activity logs: Retained only as long as needed for security, auditing, and troubleshooting.
*   Information stored on your device: Retained until you clear the Application's storage or uninstall the Application. Offline attendance records are kept until they are sent to the server.
*   Emails you send to the Service Provider: Retained only as long as needed to respond to your request, unless longer retention is required by law.

To delete your account and its data, contact your organization's administrator, or send a request to kctapps@gmail.com from the email address associated with your account. The Service Provider will process the request together with your organization.

**Children**

The Application is intended for use by employees and members of organizations, and it is not directed at children under the age of 13. The Service Provider does not knowingly collect personally identifiable information from children under 13.

If you have reason to believe that a child has provided personally identifiable information through the Application, please contact the Service Provider at kctapps@gmail.com so that they will be able to take the necessary actions, including deleting that information.

**Security**

The Service Provider is concerned about safeguarding the confidentiality of your information. All communication between the Application and its servers uses HTTPS. Access to data is limited by account, role, and organization. Signed-in sessions end automatically after a period of inactivity, and devices can be revoked from your account. Information stored on your device is kept in the Application's private storage, which is protected by your device's operating system. No method of transmission or storage is completely secure, so the Service Provider cannot guarantee absolute security.

**Data Breach Notification**

If a data breach occurs that affects your personal data, the Service Provider will notify your organization and, where required, you and the relevant authorities, in accordance with applicable legal requirements, including providing information about the nature of the breach and the steps being taken to address it.

**Changes**

The Service Provider may update this Privacy Policy from time to time, for example when new features are added to the Application. The Service Provider will notify you of material changes by posting the updated Privacy Policy with an effective date. Where required by law, the Service Provider will seek your consent to material changes before they take effect.

Previous versions of this Privacy Policy will be maintained and made available upon request by contacting the Service Provider at kctapps@gmail.com.

This privacy policy is effective as of 2026-12-21

**Your Consent**

By using the Application, you acknowledge the processing described in this Privacy Policy. Where processing is based on consent, you may withdraw consent at any time by revoking the Application's permissions or uninstalling the Application, without affecting processing carried out before withdrawal.

**Contact Us**

If you have any questions regarding privacy while using the Application, or have questions about the practices, please contact the Service Provider via email at kctapps@gmail.com.
