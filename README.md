# DevOps Conception Class

Course guide and practice worksheets for the class project: a **Flutter app with a Laravel API**.

This repository contains the lesson handouts. Students fork it or copy the lesson files, then complete the exercises on their own branches.

## Lessons

| Lesson | Topic | File |
| --- | --- | --- |
| 2 | Design a CI/CD pipeline | this file |
| 3 | Git collaboration: branch, PR, merge, tag | [LESSON_3_PRACTICE.md](LESSON_3_PRACTICE.md) |
| 4 | CI checks with GitHub Actions | [LESSON_4_PRACTICE.md](LESSON_4_PRACTICE.md) |
| Setup | Install PHP + Composer on Windows | [INSTALL_PHP_COMPOSER_WIN.md](INSTALL_PHP_COMPOSER_WIN.md) |

## Lesson 2: My CI/CD pipeline

Fill in the details for your own project.

- **Student:** [Name]
- **Project:** [Flutter app + Laravel API]
- **Trigger:** [Push to practice branch]
- **Target:** [Staging + test device]

### Pipeline design

`Code → Test → Build → Release → Deploy`

| Stage | Action | Person | Output | Mode |
| --- | --- | --- | --- | --- |
| 1. Code | [action] | [person] | [output] | [auto/manual] |
| 2. Test | [action] | [person] | [output] | [auto/manual] |
| 3. Build | [action] | [person] | [output] | [auto/manual] |
| 4. Release | [action] | [person] | [output] | [auto/manual] |
| 5. Deploy | [action] | [person] | [output] | [auto/manual] |

### Controls

- **On test/build failure:** …
- **Release approval by:** …
- **After deployment, check:** …
- **If deployment fails:** …
- **Feedback for the next change:** …

### Diagram (optional)

Add a `pipeline.png` image to the repository, then uncomment the line below to show it.

<!-- ![My pipeline](pipeline.png) -->
