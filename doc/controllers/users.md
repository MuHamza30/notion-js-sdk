# Users

All actions in a Notion workspace are associated to a [user](https://developers.notion.com/reference/user), whether it be a bot via a [Notion integration](https://developers.notion.com/docs/getting-started) or a person interacting with Notion’s UI.

These endpoints allow developers to interact with users programmatically by [listing all users](https://developers.notion.com/reference/get-user), [retrieving information about your integration’s bot](https://developers.notion.com/reference/get-self), or [retrieving a specific user](https://developers.notion.com/reference/get-user) in your Notion workspace.

To learn more, read [Notion’s official documentation](https://developers.notion.com/reference/user) for endpoints related to users.

```ts
const usersController = new UsersController(client);
```

## Class Name

`UsersController`

## Methods

* [Retrieve a User](../../doc/controllers/users.md#retrieve-a-user)
* [List All Users](../../doc/controllers/users.md#list-all-users)
* [Retrieve Your Token S Bot User](../../doc/controllers/users.md#retrieve-your-token-s-bot-user)


# Retrieve a User

Retrieve a user object using the ID specified in the request path.

```ts
async retrieveAUser(
  id: string,
  notionVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `notionVersion` | `string \| undefined` | Header, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const id = '{{USER_ID}}';

const notionVersion = '{{NOTION_VERSION}}';

try {
  const { result, ...httpResponse } = await usersController.retrieveAUser(
    id,
    notionVersion
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response

```
{
  "object": "user",
  "id": "6794760a-1f15-45cd-9c65-0dfe42f5135a",
  "name": "Aman Gupta",
  "avatar_url": null,
  "type": "person",
  "person": {
    "email": "XXXXXXXXXXX"
  }
}
```


# List All Users

Returns a paginated list of user objects for a workspace

```ts
async listAllUsers(
  notionVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notionVersion` | `string \| undefined` | Header, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const notionVersion = '{{NOTION_VERSION}}';

try {
  const { result, ...httpResponse } = await usersController.listAllUsers(notionVersion);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response

```
{
  "object": "list",
  "results": [
    {
      "object": "user",
      "id": "6794760a-1f15-45cd-9c65-0dfe42f5135a",
      "name": "Aman Gupta",
      "avatar_url": null,
      "type": "person",
      "person": {
        "email": "XXXXXXXXXX"
      }
    },
    {
      "object": "user",
      "id": "92a680bb-6970-4726-952b-4f4c03bff617",
      "name": "Leotastic",
      "avatar_url": null,
      "type": "bot",
      "bot": {
        "owner": {
          "type": "workspace",
          "workspace": true
        }
      }
    }
  ],
  "next_cursor": null,
  "has_more": false
}
```


# Retrieve Your Token S Bot User

```ts
async retrieveYourTokenSBotUser(
  notionVersion?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notionVersion` | `string \| undefined` | Header, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const notionVersion = '{{NOTION_VERSION}}';

try {
  const { result, ...httpResponse } = await usersController.retrieveYourTokenSBotUser(notionVersion);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response

```
{
  "object": "user",
  "id": "92a680bb-6970-4726-952b-4f4c03bff617",
  "name": "Leotastic",
  "avatar_url": null,
  "type": "bot",
  "bot": {
    "owner": {
      "type": "workspace",
      "workspace": true
    }
  }
}
```

