**WORK IN PROGRESS**

Request-a-team supports the application of sensitivity labels to a created team. 

This functionality needs to be enabled and configured for it to work.

_Note - Due to limitations in the Microsoft Graph API, labels can only be applied using the Delegated permissions model. This means a Service Account (this can be the same one used for Request-a-team) is required. This account must NOT have MFA configured.

The username and password for this account is stored in Key Vault in order to ensure it is as secure as possible.

When this restriction is removed, we will update Request-a-team to use Application permissions, removing the need for a NO MFA Service Account.
_

