From time to time you may need to update/refresh the client secret used in the Azure AD app of request-a-team.

When you deploy Request-a-team, the secret generated for the Azure AD app has a default expiry of 1 year from the date the deployment script was executed.

It is advisable to note down the date that the secret will expire as once this has expired, the Logic Apps for creating teams will fail until a new secret is created and the key vault updated.

Follow this process to create a new secret and update Request-a-team to use the new value:

1. When the secret expires or shortly before this period, create a new secret through the Azure portal and copy the value.
2. Execute the 'refreshclientsecret.ps1' PowerShell script, providing the appropriate parameters including the secret value you just copied.

Once the script is complete, Request-a-team is now using the updated secret and will continue to operate as normal. 