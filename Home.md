Welcome to the eslint-config-agoda wiki!

# How to publish a prerelease

You can use our GitHub workflow to publish a prerelease to NPM from your branch.

1. Go to [Actions](https://github.com/agoda-com/eslint-config-agoda/actions) tab of this project

2. Select the workflow [Publish to NPM registry (Prerelease)](https://github.com/agoda-com/eslint-config-agoda/actions/workflows/manual-publish.yml)

3. Click `Run workflow` dropdown

4. Click the branch dropdown

5. Select your branch

![instruction](https://github.com/user-attachments/assets/5dc4a90b-2bbe-46e1-9f5d-c9951a2efe62)

6. Click `Run workflow` button

![run-workflow](https://github.com/user-attachments/assets/68da1b62-9748-44b2-a18d-d195bccf33bc)

7. Go to Actions tab again, you should see your workflow being executed, click on the workflow

![workflow-executing](https://github.com/user-attachments/assets/5bebcd7b-8b8d-4b87-8a1e-efbf4410c06a)

8. Click `build` step

![build-step](https://github.com/user-attachments/assets/db4c1a38-4c69-4571-989b-99934953fd18)

9. Click on the step `Run pnpm publish --tag alpha --no-git-checks` to expand the log

10. Your prerelease version is at the end of the log, in this case is `4.6.1-without-style.13.1`

![published-version](https://github.com/user-attachments/assets/89b50d17-a18d-4dde-b3cb-86baf3508a02)

