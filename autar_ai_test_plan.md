# Autar AI Manual Test Plan

This test plan is organized by functional area to validate core workflows, authentication, repository management, analysis execution, profile management, and orchestration in Autar AI. Each test case includes a path (Happy/Unhappy), description, detailed steps, and expected results with error codes where applicable.

---

## 1. Authentication & Authorization

### 1.1 User Registration

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Sign up with new email and password            | 1. Navigate to sign up page<br>2. Enter unique, valid email and strong password<br>3. Submit form | Account created successfully<br>User auto-signed in<br>Redirected to dashboard/welcome page                              |
| Happy   | Sign up via GitHub OAuth                       | 1. Click "Sign up with GitHub"<br>2. Complete GitHub OAuth flow<br>3. Authorize app              | Account created using GitHub identity<br>User signed in<br>Redirected to dashboard                                       |
| Happy   | Sign up via GitLab OAuth                       | 1. Click "Sign up with GitLab"<br>2. Complete GitLab OAuth flow<br>3. Authorize app              | Account created using GitLab identity<br>User signed in<br>Redirected to dashboard                                       |
| Happy   | Sign up via Google OAuth                       | 1. Click "Sign up with Google"<br>2. Complete Google OAuth flow<br>3. Authorize app              | Account created using Google identity<br>User signed in<br>Redirected to dashboard                                       |
| Unhappy | Sign up with already registered email          | 1. Navigate to sign up page<br>2. Enter email that exists in system<br>3. Submit form            | Error displayed: "This email is already registered. Please Sign In or use a different email." (AUTH_E001)                |
| Unhappy | Sign up with weak password                     | 1. Navigate to sign up page<br>2. Enter valid email and weak password<br>3. Submit form          | Error displayed: "Password does not meet security requirements" (minimum length, complexity validation)                   |
| Unhappy | Sign up with invalid email format              | 1. Navigate to sign up page<br>2. Enter malformed email address<br>3. Submit form                | Error displayed: "Please enter a valid email address"                                                                     |

### 1.2 User Authentication

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Sign in with valid email and password          | 1. Navigate to sign in page<br>2. Enter valid credentials<br>3. Submit form                       | User authenticated successfully<br>Redirected to dashboard                                                                |
| Happy   | Sign in via Google OAuth                       | 1. Click "Sign in with Google"<br>2. Complete Google OAuth flow                                   | User authenticated via Google<br>Redirected to dashboard                                                                  |
| Happy   | Sign in via GitHub OAuth                       | 1. Click "Sign in with GitHub"<br>2. Complete GitHub OAuth flow                                   | User authenticated via GitHub<br>Redirected to dashboard                                                                  |
| Happy   | Sign in via GitLab OAuth                       | 1. Click "Sign in with GitLab"<br>2. Complete GitLab OAuth flow                                   | User authenticated via GitLab<br>Redirected to dashboard                                                                  |
| Unhappy | Sign in with incorrect password                | 1. Navigate to sign in page<br>2. Enter valid email with wrong password<br>3. Submit form         | Error displayed: "Invalid email or password. Please try again." (AUTH_E002)                                              |
| Unhappy | Sign in with non-existent email                | 1. Navigate to sign in page<br>2. Enter unregistered email<br>3. Submit form                      | Error displayed: "Invalid email or password. Please try again." (AUTH_E002)                                              |
| Unhappy | Session timeout during active use              | 1. Sign in successfully<br>2. Leave session idle until expiration<br>3. Attempt any action        | Error displayed: "Your session has expired. Please sign in again." (AUTH_E005)<br>Redirected to sign in page            |

### 1.3 OAuth Integration & Conflicts

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Unhappy | OAuth email conflict with existing account     | 1. Attempt OAuth sign in with provider (Google/GitHub/GitLab)<br>2. Provider email matches existing account created via different method | Error displayed: "Account conflict detected. Please sign in with your email and password, then link your [Provider] account in your settings." (AUTH_E003) |
| Unhappy | Revoked OAuth provider access                  | 1. Sign in via OAuth provider<br>2. Revoke app access from provider settings<br>3. Attempt to use OAuth-dependent feature | Error displayed: "Access to [Provider Name] was revoked. Please reconnect your account to continue." (AUTH_E004)        |
| Unhappy | OAuth provider service unavailable             | 1. Simulate OAuth provider downtime<br>2. Attempt OAuth sign in/sign up                           | Error displayed: "Failed to connect to [Provider Name]. Please try again later."                                         |

---

## 2. Repository Connection & Management

### 2.1 Repository Provider Connection

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Connect GitHub repository provider             | 1. Navigate to repository connection page<br>2. Click "Connect GitHub"<br>3. Complete OAuth authorization<br>4. Return to app | GitHub connected successfully<br>Available repositories displayed                                                         |
| Happy   | Connect GitLab repository provider             | 1. Navigate to repository connection page<br>2. Click "Connect GitLab"<br>3. Complete OAuth authorization<br>4. Return to app | GitLab connected successfully<br>Available repositories displayed                                                         |
| Happy   | Connect Bitbucket repository provider          | 1. Navigate to repository connection page<br>2. Click "Connect Bitbucket"<br>3. Complete OAuth authorization<br>4. Return to app | Bitbucket connected successfully<br>Available repositories displayed                                                      |
| Unhappy | Repository provider connection failure (network issue) | 1. Disable network connectivity<br>2. Attempt to connect repository provider                    | Error displayed: "Failed to connect to [Provider Name]. Please check your connection or try again later." (REPO_E001)    |
| Unhappy | Repository provider service outage             | 1. Simulate provider API unavailability<br>2. Attempt to connect repository provider              | Error displayed: "Failed to connect to [Provider Name]. Please check your connection or try again later." (REPO_E001)    |

### 2.2 Repository Selection & Access

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Select and connect public repository           | 1. From connected provider, browse repositories<br>2. Select public repository<br>3. Confirm selection | Repository connected successfully<br>Ready for analysis                                                                   |
| Happy   | Select and connect private repository          | 1. From connected provider, browse repositories<br>2. Select private repository<br>3. Grant additional permissions if prompted | Private repository connected successfully<br>Ready for analysis                                                           |
| Unhappy | Attempt to access repository with expired token | 1. Wait for OAuth token expiration<br>2. Attempt to select/access repository                     | Error displayed: "Access denied. Please ensure your [Provider Name] token has read access to this repository." (REPO_E002) |
| Unhappy | Attempt to access repository with insufficient permissions | 1. Use token without read access scope<br>2. Attempt to select repository                        | Error displayed: "Access denied. Please ensure your [Provider Name] token has read access to this repository." (REPO_E002) |
| Unhappy | Attempt to access deleted/unavailable repository | 1. Connect to repository<br>2. Delete repository from provider<br>3. Attempt to access from Autar AI | Error displayed: "Repository not found or access denied. Please verify the repository exists and you have access."       |

### 2.3 ZIP File Upload

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Upload valid ZIP file under size limit         | 1. Navigate to upload page<br>2. Select valid .zip file (<500MB)<br>3. Confirm upload             | File uploaded successfully<br>Contents validated<br>Ready for analysis                                                    |
| Unhappy | Upload ZIP file exceeding size limit (500MB)   | 1. Navigate to upload page<br>2. Select .zip file >500MB<br>3. Attempt upload                     | Error displayed: "File too large. The maximum upload size is 500MB." (REPO_E003)                                         |
| Unhappy | Upload corrupted ZIP file                      | 1. Navigate to upload page<br>2. Select corrupted/invalid .zip file<br>3. Attempt upload          | Error displayed: "Invalid file format. Please upload a standard .zip archive." (REPO_E004)                               |
| Unhappy | Upload non-ZIP file with .zip extension        | 1. Navigate to upload page<br>2. Rename non-zip file with .zip extension<br>3. Attempt upload     | Error displayed: "Invalid file format. Please upload a standard .zip archive." (REPO_E004)                               |
| Unhappy | Upload empty ZIP file                          | 1. Navigate to upload page<br>2. Create and upload empty .zip archive<br>3. Attempt upload        | Error displayed: "ZIP file is empty or contains no valid files for analysis."                                            |

---

## 3. Analysis Execution & Workflow

### 3.1 Analysis Initiation

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Run analysis on small public repository        | 1. Select small, valid public repository<br>2. Click "Start Analysis"<br>3. Monitor progress      | Analysis initiates successfully<br>Progress indicator displays<br>Analysis completes<br>Report generated and displayed   |
| Happy   | Run analysis on small ZIP file                 | 1. Upload small valid ZIP file<br>2. Click "Start Analysis"<br>3. Monitor progress                | Analysis initiates successfully<br>Progress indicator displays<br>Analysis completes<br>Report generated and displayed   |
| Happy   | Run analysis on large private repository       | 1. Select large private repository<br>2. Click "Start Analysis"<br>3. Monitor progress and performance<br>4. Note completion time | Analysis completes within acceptable timeframe<br>Report accurate and comprehensive<br>Performance metrics acceptable    |
| Unhappy | Attempt to start analysis without repository selection | 1. Navigate to analysis page<br>2. Click "Start Analysis" without selecting repo/file        | Error displayed: "Please select a repository or upload a file before starting analysis."                                 |
| Unhappy | Start analysis with missing required parameters | 1. Trigger analysis with missing jobId or repoId (via API/direct action)<br>2. Observe behavior  | Workflow fails to start<br>Error logged in backend<br>User sees error message: "Unable to start analysis. Please try again." |

### 3.2 Analysis Execution & Monitoring

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Monitor analysis progress in real-time         | 1. Start analysis<br>2. Observe progress updates<br>3. Verify status transitions                  | Progress updates display correctly<br>Status transitions: PENDING → RUNNING → COMPLETED                                  |
| Unhappy | Analysis timeout on extremely large repository | 1. Select extremely large/complex repository<br>2. Start analysis<br>3. Wait for timeout          | Message displayed: "Analysis is taking longer than expected. We are still working on it, or the repository may be too complex. Check back soon." (ANALYSIS_E002) |
| Unhappy | Analysis engine crash due to problematic files | 1. Upload repository with corrupted/unsupported files<br>2. Start analysis<br>3. Observe failure  | Analysis stops gracefully<br>Error logged internally<br>User sees: "Analysis failed due to an unexpected server error. We've logged the issue. Please try running the analysis again." (ANALYSIS_E001) |
| Unhappy | Analysis fails due to unsupported file types   | 1. Upload ZIP with only unsupported file types<br>2. Start analysis                               | Analysis completes with warning or error: "No supported files found for analysis. Please ensure repository contains code files." |

### 3.3 Analysis Cancellation & Concurrent Execution

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Unhappy | Cancel analysis during execution               | 1. Start analysis<br>2. During execution, click "Cancel"<br>3. Confirm cancellation               | Analysis terminates gracefully<br>Job status set to CANCELLED<br>No partial report saved/displayed<br>Resources cleaned up |
| Unhappy | Cancel analysis during critical activity       | 1. Start analysis<br>2. Cancel during container creation or LLM processing<br>3. Observe behavior | Workflow cancelled<br>Cleanup activities executed<br>Job status: CANCELLED<br>Resources released                         |
| Unhappy | Attempt to start second analysis while first is running | 1. Start first analysis<br>2. Before completion, attempt to start second analysis           | Second analysis blocked or queued<br>Message displayed: "You already have one analysis running. Please wait for the current job to complete before starting a new one." (ANALYSIS_E003) |
| Unhappy | Rapid consecutive analysis requests            | 1. Start analysis<br>2. Immediately cancel<br>3. Immediately start new analysis<br>4. Repeat      | System handles requests gracefully<br>Previous analysis cleaned up before new one starts<br>No resource conflicts        |

---

## 4. Profile Management & Account Settings

### 4.1 Profile Viewing & Access Control

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | View user profile while authenticated          | 1. Sign in successfully<br>2. Navigate to profile page                                             | Profile information displayed correctly<br>Shows user details, connected accounts, preferences                            |
| Unhappy | Attempt to view profile without authentication | 1. Clear session/logout<br>2. Navigate directly to profile URL                                     | Redirected to sign in page<br>Error message: "Please sign in to view your profile."                                      |
| Unhappy | View profile with expired session              | 1. Sign in<br>2. Wait for session expiration<br>3. Navigate to profile page                       | Redirected to sign in page<br>Message: "Your session has expired. Please sign in again." (AUTH_E005)                     |

### 4.2 OAuth Account Management - GitHub

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Disconnect GitHub from profile                 | 1. Navigate to profile page<br>2. Locate GitHub connection<br>3. Click "Disconnect"<br>4. Confirm action | GitHub disconnected successfully<br>Confirmation message displayed<br>GitHub no longer appears as connected               |
| Happy   | Reconnect GitHub after disconnection           | 1. Disconnect GitHub<br>2. Click "Connect GitHub"<br>3. Complete OAuth flow                       | GitHub reconnected successfully<br>Repositories accessible again                                                          |
| Unhappy | Attempt to disconnect GitHub when not connected | 1. Ensure GitHub not connected<br>2. Navigate to profile<br>3. Verify disconnect option unavailable | Disconnect option disabled or not shown<br>Message: "GitHub is not connected to your account."                           |
| Unhappy | Disconnect GitHub with expired session         | 1. Sign in<br>2. Wait for session expiration<br>3. Attempt to disconnect GitHub                   | Redirected to sign in page<br>Message: "Your session has expired. Please sign in again." (AUTH_E005)                     |

### 4.3 OAuth Account Management - GitLab

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Disconnect GitLab from profile                 | 1. Navigate to profile page<br>2. Locate GitLab connection<br>3. Click "Disconnect"<br>4. Confirm action | GitLab disconnected successfully<br>Confirmation message displayed<br>GitLab no longer appears as connected               |
| Happy   | Reconnect GitLab after disconnection           | 1. Disconnect GitLab<br>2. Click "Connect GitLab"<br>3. Complete OAuth flow                       | GitLab reconnected successfully<br>Repositories accessible again                                                          |
| Unhappy | Attempt to disconnect GitLab when not connected | 1. Ensure GitLab not connected<br>2. Navigate to profile<br>3. Verify disconnect option unavailable | Disconnect option disabled or not shown<br>Message: "GitLab is not connected to your account."                           |
| Unhappy | Disconnect GitLab with expired session         | 1. Sign in<br>2. Wait for session expiration<br>3. Attempt to disconnect GitLab                   | Redirected to sign in page<br>Message: "Your session has expired. Please sign in again." (AUTH_E005)                     |

### 4.4 OAuth Account Management - Google

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Disconnect Google from profile                 | 1. Navigate to profile page<br>2. Locate Google connection<br>3. Click "Disconnect"<br>4. Confirm action | Google disconnected successfully<br>Confirmation message displayed<br>Google no longer appears as connected               |
| Happy   | Reconnect Google after disconnection           | 1. Disconnect Google<br>2. Click "Connect Google"<br>3. Complete OAuth flow                       | Google reconnected successfully                                                                                           |
| Unhappy | Attempt to disconnect Google when not connected | 1. Ensure Google not connected<br>2. Navigate to profile<br>3. Verify disconnect option unavailable | Disconnect option disabled or not shown<br>Message: "Google is not connected to your account."                           |
| Unhappy | Disconnect Google with expired session         | 1. Sign in<br>2. Wait for session expiration<br>3. Attempt to disconnect Google                   | Redirected to sign in page<br>Message: "Your session has expired. Please sign in again." (AUTH_E005)                     |

### 4.5 Password Management

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Change password successfully                   | 1. Navigate to profile page<br>2. Click "Change Password"<br>3. Enter current password<br>4. Enter new strong password<br>5. Confirm new password<br>6. Submit | Password updated successfully<br>Confirmation message displayed<br>User remains signed in                                 |
| Unhappy | Change password with incorrect current password | 1. Navigate to profile<br>2. Click "Change Password"<br>3. Enter wrong current password<br>4. Enter new password<br>5. Submit | Error displayed: "Current password is incorrect."<br>Password not changed                                                 |
| Unhappy | Change password with weak new password         | 1. Navigate to profile<br>2. Click "Change Password"<br>3. Enter correct current password<br>4. Enter weak new password<br>5. Submit | Error displayed: "New password does not meet security requirements."<br>Lists requirements (length, complexity)           |
| Unhappy | Change password with mismatched confirmation   | 1. Navigate to profile<br>2. Click "Change Password"<br>3. Enter correct current password<br>4. Enter new password<br>5. Enter different confirmation password<br>6. Submit | Error displayed: "New passwords do not match."<br>Password not changed                                                    |
| Unhappy | Change password with expired session           | 1. Sign in<br>2. Wait for session expiration<br>3. Attempt to change password                     | Redirected to sign in page<br>Message: "Your session has expired. Please sign in again." (AUTH_E005)                     |
| Unhappy | Change password while using OAuth-only account | 1. Sign in via OAuth (no password set)<br>2. Navigate to password change                          | Option unavailable or message displayed: "Password management not available for OAuth-only accounts."                     |

---

## 5. Temporal Workflow Orchestration

### 5.1 Workflow Initialization

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Start workflow with valid parameters           | 1. Trigger analysis with valid jobId and repoId<br>2. Verify workflow initialization              | Workflow starts successfully<br>Initial activities execute<br>Job status: PENDING → RUNNING                               |
| Unhappy | Start workflow with missing jobId              | 1. Attempt to trigger workflow without jobId<br>2. Observe behavior                                | Workflow fails to start<br>Error logged: "Missing required parameter: jobId"<br>User sees error message                   |
| Unhappy | Start workflow with invalid repoId             | 1. Trigger workflow with non-existent repoId<br>2. Observe behavior                                | Workflow fails to start or fails during initialization<br>Error logged<br>Job status: FAILED                              |
| Unhappy | Start workflow with malformed parameters       | 1. Send malformed JSON or invalid data types<br>2. Attempt to start workflow                       | Request validation fails<br>Error returned: "Invalid request parameters"<br>Workflow not initiated                        |

### 5.2 Activity Execution & Error Handling

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Activity completes successfully                | 1. Start workflow<br>2. Monitor activity execution (git clone, analysis, report generation)       | All activities complete successfully<br>Workflow progresses through stages<br>Job status: COMPLETED                       |
| Unhappy | Activity timeout during git clone              | 1. Use extremely large repository or throttled network<br>2. Start analysis<br>3. Wait for timeout | Git clone activity times out<br>Workflow fails<br>Cleanup activities execute<br>Job status: FAILED<br>Error logged       |
| Unhappy | Activity fails after all retries (LLM API)     | 1. Configure invalid AI API key<br>2. Start analysis<br>3. Observe retry behavior                 | Activity retries according to policy<br>All retries exhausted<br>Workflow fails<br>Job status: FAILED<br>Error logged: "AI service authentication failed" |
| Unhappy | Activity fails due to resource constraints     | 1. Simulate out-of-memory or disk space issue<br>2. Start analysis<br>3. Observe failure          | Activity fails<br>Error logged with resource details<br>Cleanup executed<br>Job status: FAILED                           |
| Unhappy | Network interruption during activity execution | 1. Start analysis<br>2. Simulate network failure during external API call<br>3. Observe recovery  | Activity retries<br>If retries succeed, workflow continues<br>If retries exhausted, workflow fails gracefully             |

### 5.3 Workflow Lifecycle Management

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Happy   | Query workflow progress for active job         | 1. Start analysis<br>2. Query progress via API or UI<br>3. Verify response                        | Progress information returned correctly<br>Current stage, completion percentage, elapsed time displayed                   |
| Unhappy | Query workflow progress for non-existent job   | 1. Query progress using random/invalid jobId<br>2. Observe response                                | API returns null or 404<br>Error message displayed: "Job not found. Please verify the job ID."                           |
| Unhappy | Workflow cancellation during container creation | 1. Start analysis<br>2. Cancel immediately after container creation begins<br>3. Observe cleanup  | Workflow cancelled<br>Container destroyed<br>Cleanup activities complete<br>Job status: CANCELLED<br>No resource leaks   |
| Unhappy | Workflow cancellation during LLM processing    | 1. Start analysis<br>2. Cancel during LLM analysis activity<br>3. Observe cleanup                 | Workflow cancelled<br>LLM request terminated<br>Cleanup activities complete<br>Job status: CANCELLED                     |

### 5.4 Workflow Resilience & Recovery

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Unhappy | Workflow worker crash during execution         | 1. Start analysis<br>2. Kill Temporal worker process<br>3. Restart worker<br>4. Observe recovery  | Workflow resumes from last persisted checkpoint<br>No data loss<br>Analysis continues or fails gracefully based on state  |
| Unhappy | Workflow worker restart during critical section | 1. Start analysis<br>2. Restart worker during transaction/critical activity<br>3. Observe behavior | Workflow recovers<br>Activity re-executes if needed (idempotency)<br>Job completes or fails appropriately                |
| Unhappy | Database connection loss during workflow       | 1. Start analysis<br>2. Simulate database connectivity issue<br>3. Observe behavior                | Workflow activities retry database operations<br>If connection restored, workflow continues<br>Otherwise fails with appropriate error |
| Unhappy | Temporal server unavailability                 | 1. Start analysis<br>2. Simulate Temporal server downtime<br>3. Observe worker behavior           | Worker attempts to reconnect<br>Pending workflows queue<br>Resume processing when server restored<br>No workflow data loss |

---

## 6. System-Wide Error Handling & Edge Cases

### 6.1 Browser & Client-Side Issues

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Unhappy | Access application with unsupported browser    | 1. Use outdated browser (e.g., IE11, old Safari)<br>2. Navigate to application                    | Warning displayed: "Your browser is not supported. Please use a modern browser for the best experience." (UI_E001)<br>Basic functionality may be degraded |
| Unhappy | JavaScript disabled in browser                 | 1. Disable JavaScript<br>2. Attempt to use application                                            | Static error page displayed: "JavaScript is required to use this application. Please enable JavaScript in your browser." |
| Unhappy | Browser extension interference                 | 1. Install conflicting browser extensions<br>2. Use application<br>3. Observe unexpected behavior | Application logs client-side errors<br>User may see degraded functionality<br>Console suggests disabling extensions      |

### 6.2 API Rate Limiting & Resource Management

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Unhappy | Exceed API rate limit                          | 1. Rapidly trigger multiple API requests<br>2. Exceed rate limit threshold                         | HTTP 429 response<br>Error displayed: "Too many requests. Please slow down and try again later." (API_E001)<br>Retry-After header included |
| Unhappy | Concurrent request limit exceeded              | 1. Open multiple browser tabs<br>2. Simultaneously trigger same action<br>3. Observe behavior     | System queues or rejects excess requests<br>Message: "Request limit reached. Please wait before retrying."               |
| Unhappy | Large payload rejection                        | 1. Attempt to submit request with payload exceeding limits<br>2. Observe response                  | HTTP 413 response<br>Error: "Request payload too large. Please reduce the size and try again."                           |

### 6.3 Network & Connectivity Issues

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Unhappy | Network interruption during file upload        | 1. Start uploading large ZIP file<br>2. Disconnect network mid-upload<br>3. Restore connection    | Upload fails gracefully<br>Error message: "Upload failed due to network interruption. Please try again."<br>Option to retry provided |
| Unhappy | Slow network connection                        | 1. Throttle network to very slow speed<br>2. Perform various operations<br>3. Observe behavior    | Loading indicators displayed appropriately<br>Timeout mechanisms prevent indefinite hangs<br>User informed of delays      |
| Unhappy | DNS resolution failure                         | 1. Configure DNS to fail for application domain<br>2. Attempt to access application               | Browser shows standard DNS error<br>Application-level error handling not triggered                                        |

### 6.4 Data Validation & Input Sanitization

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Unhappy | SQL injection attempt in input fields          | 1. Enter SQL injection payloads in text inputs<br>2. Submit forms                                  | Input sanitized or rejected<br>No SQL injection occurs<br>Error: "Invalid input detected."                               |
| Unhappy | XSS attempt in user-controllable fields        | 1. Enter JavaScript/HTML in text inputs<br>2. Submit and view rendered content                     | Input escaped/sanitized<br>No script execution<br>Content rendered safely                                                |
| Unhappy | Extremely long input in text fields            | 1. Enter text exceeding expected length limits<br>2. Submit form                                   | Input truncated or rejected<br>Validation error: "Input exceeds maximum length of X characters."                         |
| Unhappy | Special characters in file names               | 1. Upload file with special characters (e.g., `<>:"/\|?*`)<br>2. Process file                     | File name sanitized<br>File processed successfully with sanitized name<br>Or error if file system cannot handle          |

### 6.5 State Management & Data Integrity

| Path    | Test Case Description                          | Steps                                                                                              | Expected Result / Error Message                                                                                           |
|---------|------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Unhappy | Stale data displayed after update              | 1. View data in one tab<br>2. Update same data in another tab<br>3. Refresh first tab             | First tab shows updated data after refresh<br>No stale cache issues                                                      |
| Unhappy | Race condition in concurrent operations        | 1. Rapidly trigger same operation multiple times<br>2. Observe data consistency                    | System handles concurrent operations safely<br>Data remains consistent<br>No duplicate entries or conflicts              |
| Unhappy | Browser back button after form submission      | 1. Submit form<br>2. Navigate away<br>3. Use browser back button                                   | Previous form state not resubmitted<br>User sees confirmation or redirect