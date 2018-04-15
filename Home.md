Welcome to the AutoBotany wiki!

This project is built to be run in the cloud, with all components hosted on Gcloud, but can be transported into AWS, if you change some Google Specific functions, such as Google Storage Buckets API calls.

This project utilises OpenCV to detect a plant (uses HSV and YCB colourspaces).

The real world measurements of the plant is referenced against a QR Code that is located in the image, e.g on the plant pot.

The QR Code is assumed to be 2cm in width and height. The pixel size of the QR Code is referenced against a detected plants pixel width and height, which is then extrapolated into real world values via the 2cm QR Code.

E.G if a QR Code is 100x100 pixels, and a plant is 400x600, then the plant is 8cm wide, and 12cm tall.

The QR Code also stores the plants ID number, which is used when inserting it into the Postgres database.

The output from this application is width and height data, alongside an input and output image file.

![day16 Input](https://imgur.com/YuJP5fN) https://imgur.com/YuJP5fN

![day16 Output](https://imgur.com/iDXIT8K) https://imgur.com/iDXIT8K




An example of how detection works