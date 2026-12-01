## Title
Race Condition in Folder Creation Allows Bypassing the 10-Folder Limit

## Description
**Affected URL:** https://duststaff.pwnedbox.site/  
**Affected Endpoint:** `POST /api/folders.php`

The application enforces a maximum limit of 10 folders per workspace. However, this restriction can be bypassed by exploiting a race condition in the folder creation functionality.

When multiple folder creation requests are submitted concurrently, the application fails to properly synchronize the folder-count validation and folder creation operations. As a result, multiple requests are processed before the limit is checked or updated, allowing the user to create folders beyond the permitted limit.

During testing, the folder limit of 10 was successfully bypassed, and a total of 19 folders were created within the same workspace.

## Steps to Reproduce
1. Go to https://duststaff.pwnedbox.site/  and Log in to the application with a valid account.
2. Navigate to the **Knowledge → Folders** section of the Engineering Space.
3. Observe that the workspace has a folder creation limit of 10 folders.
4. Create folders until the workspace reaches its permitted limit.
5. Capture the folder creation request using a web proxy.
6. Duplicate the request into approximately 20–25 copies.
7. Send the duplicated requests concurrently using a parallel request feature.
8. Observe that multiple requests are accepted despite the folder limit.
9. Refresh the Folders page and verify that the workspace contains more than 10 folders.

## POC (Proof of Concept)

**Endpoint:**
`POST https://duststaff.pwnedbox.site/api/folders.php`

**Request:**
```http
POST /api/folders.php HTTP/2
Host: duststaff.pwnedbox.site
Content-Type: application/json

{"name":"a","description":"a","space_id":5}
```

The same folder-creation request was submitted concurrently in approximately 20–25 requests.

**Observed Result:**

The application successfully created 19 folders, bypassing the configured limit of 10 folders.

The attached screenshot demonstrates:
- The folder counter showing **19 / 10 folders**.
- The **Limit Bypassed (19 Folders)** indicator.
- Multiple folders created within the same Engineering Space.

**ScreenShot**

<img width="1917" height="1078" alt="Screenshot 2026-12-01 173425" src="https://github.com/user-attachments/assets/0903d3f8-1f8e-4a24-8dad-aec40defcf93" />
<img width="1917" height="922" alt="Screenshot 2026-12-01 173527" src="https://github.com/user-attachments/assets/f3a8cc14-9457-408c-aeb8-981a30809d2a" />
<img width="1917" height="1078" alt="Screenshot 2026-12-01 173748" src="https://github.com/user-attachments/assets/0e645f76-5b63-4ac8-be0c-911dede29958" />


**Video Poc**

```
https://drive.google.com/file/d/10eVewsJy3XCXzQaAK0BOItQwiN55BnX4/view?usp=sharing

```
## Impact
- **Resource-limit bypass:** Users can create substantially more folders than their permitted quota.
- **Business logic abuse:** Workspace restrictions are not reliably enforced under concurrent requests.
- **Resource consumption:** Excessive folder creation may consume additional database and application resources.
- **Potential service degradation:** Repeated exploitation could create large numbers of folders and affect workspace usability.
- **Integrity impact:** Workspace organization and resource usage can be manipulated beyond intended limits.

## Remediation
1. Enforce folder limits on the server side for every creation request.
2. Perform folder-count validation and folder creation atomically within a database transaction.
3. Use appropriate locking or serialization to prevent concurrent requests from bypassing quota checks.
4. Consider database-level enforcement or a transactional quota counter to ensure the limit cannot be exceeded.
5. Do not rely on client-side folder counters or UI restrictions for enforcement.
6. Return an appropriate error response when the folder quota has been reached.
7. Add concurrency-focused tests to verify that simultaneous requests cannot exceed the configured quota.

## References
- CWE-362: Concurrent Execution using Shared Resource with Improper Synchronization (Race Condition)
- CWE-367: Time-of-check Time-of-use (TOCTOU) Race Condition
- OWASP: Business Logic Vulnerabilities
