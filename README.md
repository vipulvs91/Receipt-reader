# Receipt Reader

Reads the text on a photographed receipt (item names and prices) with the
**Google Cloud Vision API** text detection, in a Jupyter notebook.

![Sample receipt](bill.JPG)

## How it works

1. Loads an image and base64-encodes it.
2. Sends a `TEXT_DETECTION` request to the Vision API.
3. Prints the detected text and the bounding box of where it was found.

On the sample grocery receipt it extracts the item lines and prices (for example "MOONG DAL 7LBS", "$10.99").

## Run it

1. Create a Google Cloud project, enable the **Cloud Vision API**, and download a service-account key as `credentials.json`.
   Keep this file out of git: it's a secret.
2. Install the libraries: `pip install google-api-python-client oauth2client`
3. Open [`Detect text in images.ipynb`](Detect%20text%20in%20images.ipynb), set `IMAGE_FILE` to your receipt photo, and run the cell.

Note: `oauth2client` is deprecated. For new work, use the `google-cloud-vision` client library instead.
