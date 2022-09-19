Custom fields and fieldsets are available in Snipe-IT versions 2.1.0-pre and later.
Custom fields allow you to track additional information about your assets that the default asset attributes don't cover.
Check out the short video tutorial below for a full walkthrough:

Think of custom fieldsets as collections of custom fields. You can have a custom fieldset with just one custom field in it, or multiple custom fields. The idea of fieldsets is to keep commonly used fields grouped together so you don't have to add fields one-by-one to asset models
<img width="967" alt="custom fieldsets" src="https://user-images.githubusercontent.com/57526446/190977816-615d663d-30da-408c-bc69-e30cbb64aad7.png">

Custom fieldsets are assigned at the asset model level. So, for example, if you track mobile phones as Assets, you could create custom fields for "IMEI", "SIM", "Phone Number", etc.

You would then add all of those mobile phone related fields to a new "Mobile Phones" custom fieldset, and assign it to one of your mobile phone asset models.

<img width="732" alt="custom values" src="https://user-images.githubusercontent.com/57526446/190978137-83b72c8b-33c7-4e74-8497-4dbb93b01990.png">

❗️
WARNING
Encrypting a field makes it unsearchable and unable to be sorted on in the database.

<img width="684" alt="new  fields" src="https://user-images.githubusercontent.com/57526446/190978449-81e0a9e5-9232-49d6-8622-d93343f0ff22.png">

When you're adding a field to a fieldset, you can select whether that field should be required, what order it should appear in, and then select the fieldset to add from the select box.

<img width="998" alt="customm" src="https://user-images.githubusercontent.com/57526446/190978715-2144741f-b7d2-4fc6-b21a-9db17f4d9a9e.png">

Then, for any mobile phone assets you create that belong to that asset model, the custom fields attributes will automatically appear.

To break it down step by step:

Create the new custom fields you want in your custom fieldset.
Create the new custom fieldset, and add the custom fields you just created.
Go to Admin > Asset Models and edit an asset model, selecting the custom fieldset you just created.
You can create the fields first, or the fieldset first, but be sure to add the new fields to your fieldset, and then associate that fieldset to an asset model to see those new fields on your asset forms.

Once your asset models have custom fieldsets associated with them, your new values will appear on the asset view and edit pages, and in the main asset listing table. You will be able to search/sort on these fields (as well as show/hide them in the table view) the same as you can the other built-in fields

<html>
<body>
<!--StartFragment--><h2 class="heading heading-2 header-scroll" align="" style="box-sizing: border-box; margin-top: var(--markdown-title-marginTop,1em); margin-bottom: var(--markdown-title-marginBottom,1rem); line-height: 1.25; color: rgb(56, 66, 72); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: var(--markdown-title-size,1.5em); font-weight: var(--markdown-title-weight,600); display: flex; -webkit-box-pack: start; justify-content: flex-start; -webkit-box-align: center; align-items: center; position: relative; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="heading-text" style="box-sizing: border-box; -webkit-box-flex: 1; flex: 1 1 100%;">Custom Field Validation</div><a aria-label="Skip link to Custom Field Validation" class="heading-anchor-icon fa fa-anchor" href="https://snipe-it.readme.io/docs/custom-fields#custom-field-validation" style="color: inherit; text-decoration: none; display: inline !important; font-style: normal; font-variant: normal; font-weight: normal; font-stretch: normal; line-height: 1; font-family: FontAwesome; font-size: 0.8rem !important; text-rendering: auto; -webkit-font-smoothing: antialiased; box-sizing: border-box; transition: all 0.2s ease 0s; opacity: 0; order: -1; right: 421px; margin-right: -0.8rem; transform: translateX(-100%); position: absolute !important; top: unset !important; padding: 0.8rem 0.2rem 0.8rem 0px !important;"></a></h2><p style="color: rgb(59, 59, 57) !important; box-sizing: border-box; margin-top: 0px; margin-bottom: 15px; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">We have provided support for basic input validation on the custom fields you create. When creating the fields, you'll have the option of selecting the<span> </span><code class="rdmd-code lang- theme-light" data-lang="" name="" style="box-sizing: border-box; display: inline; word-break: normal; font-family: var(--md-code-font,SFMono-Regular,Consolas,Liberation Mono,Menlo,Courier,monospace); font-size: 12.75px; background-color: var(--md-code-background,#F6F8FA); border-radius: 3px; color: var(--md-code-text); margin: 0px; padding: 0.2em 0.4em;"><span class="cm-s-neo" style="box-sizing: border-box;">Format</span></code><span> </span>the text input for your new fields should be in when your admins add or edit assets. You have several pre-defined options:</p><div class="rdmd-table" style="box-sizing: border-box; margin-top: 15px; margin-bottom: 15px !important; display: block; position: relative; color: rgb(56, 66, 72); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="rdmd-table-inner" style="box-sizing: content-box; min-width: 100%; overflow: auto; width: 421px;">

Format | Description
-- | --
ANY | No input validation. Any text is acceptable.
ALPHA | The field under validation must be entirely alphabetic characters.
ALPHA-DASH | The field under validation may have alpha-numeric characters, as well as dashes and underscores.
NUMERIC | The field under validation must be numeric.
ALPHA-NUMERIC | The field under validation must be entirely alpha-numeric characters.
EMAIL | The field under validation must be formatted as an e-mail address.
DATE | The field under validation must be a valid date according to the strtotime PHP function.
URL | The field under validation must be a valid URL.
IP | The field under validation must be an IP address.
IPV4 | The field under validation must be an IPv4 address.
IPV6 | The field under validation must be an IPv6 address.
MAC | The field under validation must be a valid MAC address.
BOOLEAN | The field under validation must be able to be cast as a boolean. Accepted input are true, false, 1, 0, "1", and "0".
CUSTOM | This field allows you to use a regex expression for validation. It should start with regex: - for example, to validate that a custom field value contains a valid IMEI (15 numeric digits), you would use regex:/^[0-9]{15}$/.

</div></div><blockquote class="callout callout_warn" theme="🚧" style="--emoji: 1em; --icon-font: FontAwesome; border-top-right-radius: var(--markdown-radius); border-bottom-right-radius: var(--markdown-radius); box-sizing: border-box; margin: 0px 0px 15px; display: block; border-left-width: 0.25em; border-left-style: solid; border-color: var(--border); color: rgb(56, 66, 72); padding: 1.33rem; --background: #fcf8f2; --border: #f0ad4e; background: var(--background); --title: #eea236; font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h3 class="callout-heading false" style="box-sizing: border-box; line-height: 1.25; color: var(--title,--text); font-family: var(--markdown-title-font); font-size: var(--markdown-title-size,1.25em); font-weight: var(--markdown-title-weight,600); margin-top: 0px; margin-bottom: calc(0.665rem); margin-left: 1.33rem; position: relative;"><span class="callout-icon" style="font-size: var(--emoji,0); color: inherit; box-sizing: border-box; margin: 0px -0.25rem 0px calc(-1.33rem - 0.5em); float: left;">🚧</span><p style="color: inherit; box-sizing: border-box; margin: 0px;">Note:</p></h3><p style="color: rgb(59, 59, 57) !important; box-sizing: border-box; margin-bottom: 0px; margin-top: 0px; margin-left: 1.33rem; position: relative;">To import custom fields, please see the<span> </span><a target="_self" href="https://snipe-it.readme.io/docs/importing-assets" style="color: inherit; text-decoration: underline; box-sizing: border-box; transition: all 0.15s ease 0s;">Importing</a><span> </span>notes.</p></blockquote><!--EndFragment-->
</body>
</html>

## Common Custom Fields Regexes
Multiple Mac addresses: regex: `/^([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2}|([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2}(,([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2})`*/

