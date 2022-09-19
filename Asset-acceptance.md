If the asset model that an asset belongs to is part of a category that requires asset acceptance, an email will be dispatched to the user, prompting them to login and click on a link to confirm that they have received the device.

<img width="579" alt="asset categories" src="https://user-images.githubusercontent.com/57526446/190981164-411aa384-b2f9-40d7-be21-8411215bc595.png">


### Physical Signatures
Starting from version 3.6.0, you can require a physical signature on asset with the asset acceptance/declination. With this enabled, users will be prompted with an on-screen signature box where they can sign their name with their mouse, or their finger on any touch-enabled device.

To enable this, simply turn it on in your Admin > Settings.

🚧
Important
Remember that you must enable the acceptance requirement at the category level for your users to actually receive the email requiring them to accept an asset. This provides more granular acceptance options for a wider range of asset type.

<img width="586" alt="update category" src="https://user-images.githubusercontent.com/57526446/190981746-0f08fbde-8984-4fd3-b118-1635b1344ace.png">

Viewing Signatures
To review acceptance signatures, simply go to the asset's History tab. (You may need to show the column using the column selector.)


![signature type](https://user-images.githubusercontent.com/57526446/190982006-f830aa80-9796-4696-82c6-bb02533d25c8.png)

Once visible, the asset history tab will show the signatures of all users who have signed for acceptance of an asset

![view assets](https://user-images.githubusercontent.com/57526446/190982215-63c13d7d-10f0-4804-85cf-8c00f1d107f6.png)

Clicking on the signature will display a larger version.

![signature value](https://user-images.githubusercontent.com/57526446/190982574-b8ef86ad-f19c-47cd-800f-aa3a00116054.png)

Signatures files are stored in
`storage/private_uploads/signatures.`