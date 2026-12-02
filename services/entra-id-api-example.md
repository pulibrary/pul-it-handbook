# Entra API Example
This example was created by Microsoft to allow us to understand better the different setup and interactions needed to implement an On Behalf workflow.

We initially thought we would need the On Behalf workflow for calling the Mediaflux API.  Instead we are using a custom set of interactions that were created by Architecta.

This documentation exists to allow others to play with the workflow in the future, but there is currently no application that implements this.

# Installing the code on your desktop
The code example [exists in our pulibrary github](https://github.com/pulibrary/library-entra-poc).  
We created a fork because we did not have permissions to run some of the commands the microsoft code called.

1. Clone the repo
   ```
   git clone git@github.com:pulibrary/library-entra-poc.git
   ```
1. Run the commands in [run-it-locally-docker](https://github.com/pulibrary/library-entra-poc#run-it-locally-docker) to do the initial setup
1. Change the modes to be entra in .env file
   ```
   PORTAL_AUTH_MODE=entra          # cas | entra
   PATRON_API_AUTH_MODE=entra   # legacy | both | entra
   JOB_AUTH_MODE=legacy          # legacy | entra
   ```
1. Get the client secrets from RDSS.
   * In theory you can run the setup script to create new applications in Entra for you, but you need OIT to grant admin access if you do.
     * Also note if you are creating your own applications you will need to manually add the api into the portal under "Api permissions" "add a permission"
   * If you want to see a working set of applications look at [the portal](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationMenuBlade/~/CallAnAPI/appId/d963b789-56b3-4418-babe-c99a9421b684/isMSAApp~/false)
   and [the api](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/ApplicationMenuBlade/~/ProtectAnAPI/appId/58656b01-a310-4676-a1cb-2d775ab7867f/isMSAApp~/false) in entra.

1. Also note our fork comments out the admin permission grants in `infra/entra/setup-app-registrations.sh` because we do not have permission to run those commands.
   These commands require OIT to go into our entra app registrations and clikc on `Grant Admin Consent For Princeton University`.  Both the portal and the api need this button to be clicked.
 
