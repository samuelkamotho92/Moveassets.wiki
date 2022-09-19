To enable SCIM support, you first need to generate an API key for a Superuser. As a superuser, go to the user menu near the upper-right, and choose "Manage API keys." Click "Create New Token." Copy the token and paste that in as a "Bearer Token" on your SCIM client's configuration pages.

The SCIM client will be able to create users from your directory, and MoveAssets will try to map every field it can to the appropriate field within MoveAssets.

The Moveassets SCIM URL’s will start with https://your_servername/scim/v2/ - in most SCIM providers, you need to just place that prefix of https://your_servername/scim/v2 and the SCIM protocol will handle the rest for you.

❗️
Moveassets can only sync Users, not Groups

Moveassets only has built-in mappings for Users, but not yet for the Groups section. MoveAssets cannot sync Groups via SCIM at this time.
Fields that MOveassest Cannot Handle (yet)
displayName
externalId
Mobile Phone Number
Manager
Unsupported HTTP Verbs
DELETE is not supported by the underlying library yet

