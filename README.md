
# Getting Started with Notion API

## Introduction

Hello and welcome!

To make use of this API collection collection as it's written, please duplicate [this database template](https://www.notion.so/8e2c2b769e1d47d287b9ed3035d607ae?v=dc1b92875fb94f10834ba8d36549bd2a).

﻿Under the `Variables` tab, add your environment variables to start making requests. You will need to [create an integration](https://www.notion.so/my-integrations) to retrieve an API token. You will also need additional values, such as a database ID and page ID, which can be found in your Notion workspace or from the database template mentioned above.

For our full documentation, including sample integrations and guides, visit [developers.notion.com](https://developers.notion.com/)﻿.

Please note: Pages that are parented by a database _must_ have the same properties as the parent database. If you are not using the database template provided, the request `body` for the page endpoints included in this collection should be updated to match the properties in the parent database being used. See documentation for [Creating a page](https://developers.notion.com/reference/post-page) for more information.

To learn more about creating an access token, see our [official documentation](https://developers.notion.com/reference/create-a-token) and read our [Authorization](https://developers.notion.com/docs/authorization#step-3-send-the-code-in-a-post-request-to-the-notion-api) guide.

Need more help? Join our [developer community on Slack](https://join.slack.com/t/notiondevs/shared_invite/zt-20b5996xv-DzJdLiympy6jP0GGzu3AMg)﻿.

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install notion-sdk-ts@1.0.0
```

For additional package details, see the [Npm page for the notion-sdk-ts@1.0.0 npm](https://www.npmjs.com/package/notion-sdk-ts/v/1.0.0).

## Test the SDK

To validate the functionality of this SDK, you can execute all tests located in the `test` directory. This SDK utilizes `Jest` as both the testing framework and test runner.

To run the tests, navigate to the root directory of the SDK and execute the following command:

```bash
npm run test
```

Or you can also run tests with coverage report:

```bash
npm run test:coverage
```

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The credential object for bearerAuth |

The API client can be initialized as follows:

```ts
import { Client } from 'notion-sdk-ts';

const client = new Client({
  bearerAuthCredentials: {
    accessToken: 'AccessToken'
  },
  timeout: 0,
});
```

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Users](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/controllers/users.md)
* [Databases](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/controllers/databases.md)
* [Pages](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/controllers/pages.md)
* [Blocks](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/controllers/blocks.md)
* [Search](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/controllers/search.md)
* [Comments](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/controllers/comments.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/proxy-settings.md)

### HTTP

* [HttpRequest](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/MuHamza30/notion-js-sdk/tree/1.0.0/doc/api-error.md)

