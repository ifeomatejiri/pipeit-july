# pipeit-july

Express.js starter app with unit tests and a GitHub Actions CI/CD workflow (`test` -> `package` + ZIP artifact).

## Task 5 Reflection
**Why does each job do its own checkout instead of sharing files with the previous job?**  
Each GitHub Actions job runs on a fresh, isolated runner with no shared disk state between jobs. Checking out the repository in each job ensures clean, reproducible inputs, prevents leftover test files or local mutations from bleeding into the packaging step, and keeps jobs independent and safe to re-run.
