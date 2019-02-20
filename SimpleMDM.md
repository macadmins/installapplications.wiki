SimpleMDM does not install their own agent, so pushing out your InstallApplications package is straight forward, and can be done in two stages.

### Adding your IAs Package to the Catalog ###
1. Build your InstallApplications package and ensure it is signed.
2. Navigate to SimpleMDM and click on the Apps link in the left sidebar
3. Click the "Add App" button on the top right side of the Apps page and select "macOS Package"
4. Upload your package and press Done.
5. Ensure that you set your app to deploy to the device and not a user.


### Assigning your IAs Package for Deployment ###
1. Navigate to the Apps page in the left sidebar and then click the Assignment link.
2. If you already have an App Group set up for the target computers, add the IAs package by clicking the "Add app" dropdown and selecting your IAs package from the list.
3. If you do not already have an App Group set up for the target computers, click the "Add App Group" button at the top right and follow the workflow for adding a new app group.
More assistance for how to scope app groups is available on the [SimpleMDM support page](https://docs.simplemdm.com/article/43-deploying-and-updating-apps).
