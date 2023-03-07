## Getting started using curl

Install curl if it isn't already installed on your machine. To check if curl is installed, execute curl --version in the command line. If the output is information about the version of curl, it is installed. If you get a message similar to command not found: curl, you need to download and install curl. For more information, see [the curl project download page](https://curl.se/download.html).

Use the curl command to make your request. Pass your token in an Authorization header. Replace YOUR-TOKEN with your token.

```
curl --request GET \
--url "https://searq.org/api/feeds.json" \
--header "Accept: application/json" \
--header "Authorization: Token YOUR-TOKEN"
```