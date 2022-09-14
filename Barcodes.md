Assets tracking supports both QR codes and 1D barcode formats.
![barcodes](https://user-images.githubusercontent.com/57526446/190144601-2dd5a2c9-5bf7-4571-b8aa-8a7f99506788.png)

## QR Codes
QR codes, when scanned on a mobile device using a QR scanner app, will open the asset details page of the asset whose QR code was scanned.

## 1D Barcodes
You can select between a few different 1D barcode formats, however barcode generation will fail if your asset tags do not conform to the requirements of the 1D barcode type.

Confirm that the barcode type you've selected is compatible with your asset tags. For example, if you have selected EAN5, your asset tags need to be 5 characters, numbers only. If your asset tags are a combination of numbers and letters, that won't be compatible. That's just a limitation on the barcode specifications, not something specific to Assets tracking


## Changing your URL
If you end up changing your Assets tracking  URL and you need to generate new QR codes so that the URLs resolve to your new address, you'll need to do the following:

Update your APP_URL in your .env
Clear your config cache: php artisan config:clear
Remove all of the barcodes in your public/uploads/barcodes directory. They will be re-generated the next time you pull them up, this time with the newly updated Assets tracking URL.
Clear your browser cache
If some or all of your barcodes are still pointing to the same old URL when you refresh the barcode generator page, make sure all of the images within the public/uploads/barcodes directory have been deleted, and make sure you've cleared your browser cache.
