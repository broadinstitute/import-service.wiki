# Service Account Key Rotation
Every three months, for [security purposes](https://cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys#rotate-keys), we must rotate the keys for the `deployer` service account.
* the `deployer` SA is used by Jenkins during a release to deploy Import Service to App Engine.

The steps below describe the process for rotating keys:

## Create new key in Google Cloud Console
_This new key will replace the old key which has reached its 90-day lifetime._

* Having logged in with your `@firecloud.org` account, go to Google Cloud Console's [IAM & Admin > Service Accounts page](https://console.cloud.google.com/iam-admin/serviceaccounts?project=terra-importservice-prod) for project `terra-importservice-prod`.
* Click on the service account in question: [deployer@terra-importservice-prod.iam.gserviceaccount.com](https://console.cloud.google.com/iam-admin/serviceaccounts/details/107859327164242453834?project=terra-importservice-prod).
* Click on the `KEYS` tab.
* Click on the `ADD KEY` button.
* Select `Create new key`.
* Make sure `JSON` is selected as key type, and click on `CREATE`.
* Make sure the `.json` file was downloaded onto your computer.

## Update Vault with the new key
_Consumers of this SA key read the key from Vault; it is critical that the new key is saved to Vault._

* back up the existing Vault entry prior to overwriting it, by saving it to your local system, e.g. `vault read -field=data secret/dsde/firecloud/prod/import-service/deployer.json > ~/temp/deployer-backup.json`
* Add the new `.json` key file (that you just downloaded from Cloud Console) to Vault: `vault write secret/dsde/firecloud/prod/import-service/deployer.json @/Users/<your-username>/Downloads/<downloaded-file>.json`).

## Disable the old deployment key
_It is safer to disable the old key and smoke test instead of deleting the old key immediately. Disabling a key is reversible; deleting a key is not._

It is not possible to disable a SA key on the GCP console. You will need to use `gcloud` on your local system (e.g. `Terminal` on MacOS).

* Make sure you're authenticated with your `@firecloud.org` account on your local system via `gcloud auth`
  * `gcloud auth list` shows who you are currently logged in as; look for the asterisk
  * `gcloud auth login <email>` will log you in as the account <email>
* Run `gcloud iam service-accounts keys disable <key_id> --iam-account=deployer@terra-importservice-prod.iam.gserviceaccount.com --project=terra-importservice-prod`
  * `<key_id>` is the private key id, which can be obtained from `Key` column on the GCP console page listing keys for the deployer service account.
* Verify on the GCP console page that the key's `Status` is now `Disabled` (as opposed to `Active`).

More details on disabling service account keys can be found [here](https://cloud.google.com/iam/docs/creating-managing-service-account-keys#disabling). 

## Smoke test
* To verify the new `deployer` key, manually trigger a deployment of Import Service to production by running the `import-service-manual-deploy` job in prod Jenkins. If the deployment succeeds, the `deployer` key rotation worked.
  * Clicking "Rebuild" on the last-successful Jenkins deploy job will re-deploy the same code that is currently in production; this is a simple route to smoke-testing deploys.
  * Since this deployed a new GAE version of Import Service, also smoke test Terra prod by uploading a large/async TSV and seeing it succeed.

## Delete old key from GCP
* Assuming smoke tests passed, you can now safely delete the old key using the trash can icon in the Cloud Console UI.
  * This can be done anytime, as disabled keys are safe; however, don't forget to eventually delete!

## Delete local copies of key
_Keeping local copies of SA keys on your system is a security hazard; don't do it._
* Now that you are done with the locally-downloaded new-key .json file, and its contents are stored securely in Vault, delete your local new-key .json file. 
* Also delete the locally-downloaded backup of the old key for good measure.

## Prepare for the next rotation

* Set a Slack reminder on `#dsp-analysis-journeys` channel for the next rotation by typing something like `/remind :alert_red_light: Reminder to rotate the service account key for Import Service by following these (https://github.com/broadinstitute/import-service/wiki/Security-and-Maintenance) instructions in 85 days`.



