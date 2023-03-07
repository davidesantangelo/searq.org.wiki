When you make a request to the REST API, you will specify an HTTP method and a path. Additionally, you might also specify request headers and path, query, or body parameters. The API will return the response status code, response headers, and potentially a response body.

The REST API reference documentation describes the HTTP method, path, and parameters for every operation. It also displays example requests and responses for each operation.

To make a request, first find the HTTP method and the path for the operation that you want to use. For example, the "Get feeds" operation uses the GET method and the /feeds path. For the full reference documentation for this operation, see 

Prepend the base URL for the GitHub REST API, https://api.github.com, to the path to get the full URL: https://searq.org/api/feeds.

## Getting started using curl

Install curl if it isn't already installed on your machine. To check if curl is installed, execute curl --version in the command line. If the output is information about the version of curl, it is installed. If you get a message similar to command not found: curl, you need to download and install curl. For more information, see [the curl project download page](https://curl.se/download.html).

Use the curl command to make your request. Pass your token in an Authorization header. Replace YOUR-TOKEN with your token.

```
curl --request GET \
--url "https://searq.org/api/feeds.json" \
--header "Accept: application/json" \
--header "Authorization: Token YOUR-TOKEN"
```