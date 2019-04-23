_Move this page to the module repo!_

Many modules require credentials for accessing third-party resources. Below is some guidance for acquiring keys identified as being needed by one or more modules.

## Acquiring API Keys

* Bing API Key (bing_api) - Sign up for the free 90-day trial subscription to the Bing Search API [here](https://www.microsoft.com/cognitive-services/en-us/bing-web-search-api). Sign in to Microsoft Cognitive Services and go to the "[My Account](https://www.microsoft.com/cognitive-services/en-US/subscriptions)" tab. Click "Subscribe to new free trials" and get a key for "Bing Search - Free". The API key will be available under the "Bing Search" heading on the "My Account" page.

* BuiltWith API Key (builtwith_api) - Sign up for a free account [here](http://api.builtwith.com/). Sign in to the application. The API key will be available in the upper right hand portion of the screen.

* Censys API Key (censysio_id) - TBD

* Censys API Secret (censysio_secret) - TBD

* Flickr API Key (flickr_api) - Create a Flickr account [here](https://www.flickr.com/signup). Apply for an API key [here](https://www.flickr.com/services/apps/create/apply/) and select "APPLY FOR A NON-COMMERCIAL KEY". Enter the name of your application. Enter a description of what you are building. Check the "I acknowledge that Flickr members own all rights to their content, and that it’s my responsibility to make sure that my project does not contravene those rights." disclaimer. Read the Flickr API Terms of Use. Check the "I agree to comply with the Flickr API Terms of Use." box. There will be a 32 character "Key" and a 16 character "Secret". Recon-ng uses the "Key" only.

* FullContact API Key (fullcontact_api) - TBD

* Google API Key (google_api) - Create an API Project [here](https://console.developers.google.com/apis/dashboard). The API key will be available in the Credentials section of the API Manager console. Be sure to [enable the relevant APIs](https://support.google.com/googleapi/answer/6158841?hl=en&ref_topic=7013279).

    * YouTube Data API
    * Custom Search API

* Google Custom Search Engine (CSE) ID (google_cse) - Create a CSE [here](http://www.google.com/cse/all). The CSE ID will be available in the CSE management console. Read [here](http://support.google.com/customsearch/bin/answer.py?hl=en&answer=2631040) for guidance on configuring the CSE to search the entire web. Otherwise, the CSE will be restricted to only searching domains specified within the CSE management console. This will drastically effect the results of any module which leverages the CSE.

* Github API Key (github_api) - TBD

* Hashes.org API Key (hashes_api) - TBD

* IPInfoDB API Key (ipinfodb_api) - Create a free account [here](http://ipinfodb.com/register.php). Log in to the application [here](http://ipinfodb.com/login.php). The API key will be available on the "Account" tab.

* Jigsaw API Key (jigsaw_api) - Create an account and sign up for the $1,500/year plan [here](https://connect.data.com/registration/signup). A corporate email address is preferred. Submit a request for an API token [here](https://www.salesforce.com/form/contact/contactme.jsp?d=70130000000DElN) using the same email address that was used to create the paid account. The Jigsaw API team will look up the account to validate that it is a paid membership and issue an API token. NOTE: This is not a confirmed process, so proceed with care. If nothing else, call Salesforce and ask how to get an API key.

* PwnedList API Key (pwnedlist_api) - Contact [PwnedList](https://pwnedlist.com/contact) directly regarding API access.

* PwnedList Initialization Vector (pwnedlist_iv) - Contact [PwnedList](https://pwnedlist.com/contact) directly regarding API access.

* PwnedList Secret (pwnedlist_secret) - Contact [PwnedList](https://pwnedlist.com/contact) directly regarding API access.

* Shodan API Key (shodan_api) - Create an account or sign in to Shodan using one of the many options available [here](http://www.shodanhq.com/). The API key will be available on the right side of the screen. An upgraded account is required to access advanced search features.

* Twitter Consumer Key (twitter_api) - Create an application [here](https://dev.twitter.com/apps). The Consumer key will be available on the application management page.

* Twitter Consumer Secret (twitter_secret) - The Consumer secret will be available on the application management page for the application created above.
