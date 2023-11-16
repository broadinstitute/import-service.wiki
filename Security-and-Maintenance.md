# Service Account Key Rotation
Every three months, for [security purposes](https://cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys#rotate-keys), we must rotate the keys for the `deployer` service account.
* the `deployer` SA is used by Jenkins during a release to deploy Import Service to App Engine.

The steps below describe the process for rotating keys.

You should do these steps anywhere between 75 and 90 days since the key was last rotated. Before 75 days, Terraform will not rotate the key.

## Rotate via Terraform

Create a new PR in https://github.com/broadinstitute/terraform-ap-deployments targeting import service. You can do this by:
* changing something trivial and inconsequential in the import-service/ Terraform code, such as [this description](https://github.com/broadinstitute/terraform-ap-deployments/blob/c6fdb35c112324a90ede5e6fc204989aa479d4e5/import-service/main.tf#L42), _or_
* explicitly telling `atlantis plan` which Terraform project to look at, using the `-p` flag (see https://www.runatlantis.io/docs/using-atlantis.html#options)

Run `atlantis plan` in your PR against the import-service projects. The plan output should show that Terraform will rotate the key for the `deployer` SA.

Have someone approve your PR so that it is mergable before running `atlantis apply`.

Run `atlantis apply` in your PR against the import-service projects. This will perform the key rotation and save the new key to Vault.

Merge the PR. Make sure you have run `atlantis apply` _*before*_ merging the PR.


## Smoke test
* To verify the key was rotated, visit the [IAM & Admin > Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts?project=terra-importservice-prod) page for `terra-importservice-prod` in Google Cloud Console.
  * Click on the `deployer@terra-importservice-prod.iam.gserviceaccount.com` service account, then the "KEYS" tab.
  * There should be one key listed, and its _Key creation date_ should be today.
![Screenshot 3-30-2023 at 09 14 AM](https://user-images.githubusercontent.com/6041577/228847642-fcd2f95d-b013-4400-94c8-2fb279993279.png)


* To verify the new `deployer` key, manually trigger a deployment of Import Service to production by running the `import-service-manual-deploy` job in prod Jenkins. If the deployment succeeds, the `deployer` key rotation worked.
  * Clicking "Rebuild" on the last-successful Jenkins deploy job will re-deploy the same code that is currently in production; this is a simple route to smoke-testing deploys.
  * Since this deployed a new GAE version of Import Service, also smoke test Terra prod by uploading a large/async TSV and seeing it succeed. The `deployer` key is not involved at all in runtime operation of Import Service; however, we need to verify that the act of redeploying/restarting did not break anything.

## Prepare for the next rotation

* Set a Slack reminder on `#dsp-analysis-journeys` channel for the next rotation by typing something like `/remind #dsp-analysis-journeys :alert_red_light: Reminder to rotate the service account key for Import Service by following [these instructions](https://github.com/broadinstitute/import-service/wiki/Security-and-Maintenance) in 76 days`.



