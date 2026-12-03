# DevOps Conception Class

- Student: [YEAN RATH]

## Lesson 2: My CI/CD pipeline

- Project: [Flutter app + Laravel API]
- Trigger: [Push to practice branch]
- Target: [Staging + test device]

### Pipeline design

Develop -> Test -> Prepare release -> Deploy -> Feedback

1. Develop: Build the username/password input form in Flutter and create the POST /api/login validation endpoint in Laravel. | Developer | Committed source code
2. Test: Test login with valid credentials (returns auth token) and invalid credentials (returns 401 error). | Developer / Tester | Test results
3. Prepare release: Tag version v1.0 in Git and build the Flutter APK. | Developer | Tagged code + APK
4. Deploy: Deploy the Laravel login API to staging and install the APK on a test phone. | Operations / Tester
 | Running test app
5. Feedback: Try logging in on the device and report usability issues. | Tester / Developer
 | Improvement issue

### Controls

On test/build failure: ... | Release approval by: ...
After deployment, check: ... | If it fails: ...
Feedback for the next change: ...
Optional drawing: ![My pipeline](pipeline.png)
