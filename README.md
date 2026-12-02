EXPERIMENT 4: ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE
Objective
To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and risk level.

1. Software / Cloud Services Required
AWS Account
Microsoft Azure Account
Web Browser
Internet Connection
Cloud Services Used
<img width="191" height="65" alt="image" src="https://github.com/user-attachments/assets/b4e1250c-eecb-4474-87b3-2a8bdd7459db" />

PART A — AWS S3 STORAGE ASSESSMENT
Step 1: Login to AWS
Open the AWS Management Console.
Sign in using your AWS account.
Search for S3.
Select Amazon S3.

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/91eb011e-e5bb-4b2b-bb83-775d41a5608c" />




Step 2: Select the S3 Bucket
Click Buckets.
Select the S3 bucket created in the previous experiment.
Record:
Bucket name
AWS Region
Number/type of objects
Screenshot: S3 bucket overview.

<img width="949" height="480" alt="image" src="https://github.com/user-attachments/assets/1a913108-6d30-4466-b4b9-ca6a1d1ac4f8" />


Step 3: Check Block Public Access
Open the S3 bucket.
Select Permissions.
Locate Block public access (bucket settings).
Check Block all public access.
Record:

ON → Secure configuration
OFF → Potential public-access risk
Screenshot: Block Public Access settings.

<img width="1920" height="1200" alt="Screenshot (362)" src="https://github.com/user-attachments/assets/ca90e642-a0c7-4150-a990-18a0bccd3348" />

Step 4: Check Bucket Versioning
Select the Properties tab.
Locate Bucket Versioning.
Record whether it is:
Enabled
Disabled
Security purpose: Versioning helps recover previous versions of objects after accidental deletion or modification.

Screenshot: Bucket Versioning.
<img width="1920" height="1200" alt="Screenshot (363)" src="https://github.com/user-attachments/assets/66554d0e-71e5-45bc-8e0d-7ace1018d153" />

Step 5: Check Default Encryption
Stay in the Properties tab.
Locate Default encryption.
Record the encryption type.
Possible configurations include:

SSE-S3
SSE-KMS
DSSE-KMS
Security purpose: Encryption protects stored data from unauthorized disclosure.

Screenshot: Default Encryption.
<img width="1920" height="1200" alt="Screenshot (364)" src="https://github.com/user-attachments/assets/e5a4650d-ac77-41cc-8a41-bc2243cc9ef5" />
Step 6: Check Bucket Policy
Select Permissions.
Locate Bucket policy.
Check whether a bucket policy exists.
Record:

Policy exists
No policy
Note: A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

Screenshot: Bucket Policy section.
<img width="1920" height="1200" alt="Screenshot (365)" src="https://github.com/user-attachments/assets/dabbad52-8784-4b46-ae78-d8fb4e91783f" />

Step 7: Check Object Ownership and ACL
In Permissions, locate Object Ownership.
Record the current configuration.
A common secure configuration is: Bucket owner enforced

This means:

ACLs are disabled.
Objects are owned by the bucket owner.
Access is controlled using policies.
Screenshot: Object Ownership.
<img width="1920" height="1200" alt="Screenshot (366)" src="https://github.com/user-attachments/assets/75ad6dec-a319-48fa-99bf-912b469e2d20" />

Step 8: Check Server Access Logging
Go to Properties.
Locate Server access logging.
Record whether it is:
Enabled
Disabled
Security purpose: Logging helps investigate suspicious or unauthorized access to the bucket.

Screenshot: Server Access Logging.
<img width="1920" height="1200" alt="Screenshot (367)" src="https://github.com/user-attachments/assets/967ae4c6-07c2-49dc-abf8-db1a1de10314" />


