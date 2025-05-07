Want to try the application? Great!

To get started, make sure you have all the requirements up to date:

* Python >= 3.8

* Gradio

* Requests

* python-dotenv

To install what you need, simply run:

pip install -r requirements.txt

This project uses a .env file to load the necessary configuration variables, such as the API keys and server URL. You need to create a .env file in the root directory and add the following variables:

API_URL= https://api.jsonbin.io/v3/b/YOUR_BIN_ID
X_MASTER_KEY= <YOUR_X_MASTER_KEY>
X_ACCESS_KEY= <YOUR_X_ACCESS_KEY>
BIN_PRIVATE= true
BIN_NAME= BinName

IMPORTANT: Replace YOUR_X_MASTER_KEY, YOUR_X_ACCESS_KEY, and YOUR_BIN_ID with your own credentials and the bin ID from jsonbin.io.

Not sure where to get the data from?

* X_MASTER_KEY and X_ACCESS_KEY: These can be obtained from jsonbin.io after you create an account and generate an API key (on the dashboard).

* API_URL: It's composed of https://api.jsonbin.io/v3/b/ followed by the bin ID (which you get when you create the bin in jsonbin.io).

* BIN_NAME: It's simply a descriptive name for the bin (you can choose this yourself).

* BIN_PRIVATE: Set this to true if the bin is private (recommended), or false if it's public.
