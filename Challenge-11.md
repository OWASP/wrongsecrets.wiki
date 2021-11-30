# Challenge title

Work in progress!

## Step-by-step instructions

### Step-by-step instructions for AWS

- Log in the AWS or console.
- Assume the `cant-read-secrets` role either via console ([how to](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html)) or CLI ([how to](https://aws.amazon.com/premiumsupport/knowledge-center/iam-assume-role-cli/)).

### Step-by-step instructions for GCP

Save the following job in a file, e.g. `job.yaml`:

<details>
    <summary>Job that fetches credentials (click to expand)</summary>

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: wrongsecret-11
spec:
  template:
    spec:
      serviceAccountName: default
      containers:
        - name: gcloud
          image: gcr.io/google.com/cloudsdktool/cloud-sdk:latest
          command:
            [
              "gcloud",
              "secrets",
              "versions",
              "access",
              "latest",
              "--secret=wrongsecret-3",
            ]
      restartPolicy: Never
```

Now simply check the job's logs with `kubectl logs wrongsecret-11` and grab the secret!

</details>

## Key Takeaways

IAM is the control plane of the cloud, so a proper IAM setup is increasingly relevant:

- Use least privilege in scoping IAM permissions.
- Be careful about who (or what) can assume which roles.
- Don't allow arbitrary access to production (except in an emergency scenario).
- Forward your logs rather than granting access to the kubernetes control plane (less error prone).
