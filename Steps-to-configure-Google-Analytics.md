To configure Google Analytics, you will need three values: `GA_PROPERTY_ID`, `GA_CLIENT_EMAIL`, and `GA_PRIVATE_KEY`.

1. Visit [Google Analytics](https://analytics.google.com) and log in to the account that owns your property.
2. Navigate to **Admin** > **Property** > **Property Details** and copy the **PROPERTY_ID**. This is your `GA_PROPERTY_ID`.

    <img alt="Property ID" src="https://github.com/therealsujitk/web-app-vibrance/assets/60378235/e2a0b5da-7218-407f-8fe5-96ba152fc281" width="800">

3. Next, go to the [Google Analytics Data API Docs](https://developers.google.com/analytics/devguides/reporting/data/v1) and sign in to your account.
4. Click the **Enable the Google Analytics Data API v1** button on the **API Quickstart** page.

    <img alt="Enable API" src="https://github.com/therealsujitk/web-app-vibrance/assets/60378235/ec848035-3bfa-4a68-84ad-1a2c8fa73fe6" width="550">

5. You will be prompted to enter the name of the project; this can be anything you want. Click **Next**; this might take some time.

    <img alt="Project Name" src="https://github.com/therealsujitk/web-app-vibrance/assets/60378235/68c64fdb-50f1-46cd-8cf0-9d0ed160b90f" width="550">

6. You will then be prompted to download the credential file as a JSON file. Download this file and find the **client_email** and **private_key**. These are your `GA_CLIENT_EMAIL` and `GA_PRIVATE_KEY`, respectively.

    <img alt="Download Credential" src="https://github.com/therealsujitk/web-app-vibrance/assets/60378235/3e45b357-c349-4f99-9553-f1262d2d73a1" width="550">

7. Before entering these details in the admin dashboard, you'll need to give the **client_email** permission to access your data. Go back to [Google Analytics](https://analytics.google.com).
8. Navigate to **Admin** > **Property** > **Property Access Management** and click the **+** (plus) button.

    <img alt="Access Management" src="https://github.com/therealsujitk/web-app-vibrance/assets/60378235/3d902987-4106-40ce-9939-4d2394818701" width="800">

9. Add a new user with the email as the **client_email** and check the **Viewer** permission box.

    <img alt="Add User" src="https://github.com/therealsujitk/web-app-vibrance/assets/60378235/37595ea4-aa24-43f5-8903-4e2ef90f7823" width="800">

10. Finally, go to the admin panel and enter the three details you have collected.

    <img alt="Enter Details" src="https://github.com/therealsujitk/web-app-vibrance/assets/60378235/4905e5f4-6933-43dd-93d1-479e79a1c4dd" width="500">

That's it! You now have Google Analytics in your dashboard!

<img alt="Google Analytics Dashboard" src="https://github.com/therealsujitk/web-app-vibrance/assets/60378235/159ab5a5-88c2-4876-863b-09269fb0e784" width="800">
