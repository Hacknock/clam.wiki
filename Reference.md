# Stellaria

Stellaria class is an entry point to your application or service.

## Constructor
### [JSDoc](https://jsdoc.app/index.html)

```
Stellaria(params, name = "GCS");
```

* @param {string} [name="GCS"] - Put "GCS" if you use Google Cloud Storage
* @param {JSON} params - Setting parameter using authorization. This must include 'clientId', 'redirectUrl' and 'scope'
* @param {string} params.clientId - You get client ID from Google Cloud Platform API / Credentials.
* @param {string} params.redirectUrl - Redirect URL. It will get autorized information from Google.
* @param {string} params.scope - Scope is access permission level. Please refer to [OAuth2.0 scope on Google Developer](https://developers.google.com/identity/protocols/oauth2/scopes).

### Usage
#### Stellaria(params: JSON)
Make new instance of Stellaria with params.
If you do not set `name` argument, Stellaria connects to Google Cloud Storage as default.  
params is a json setting value to connect Google Cloud Storage.

##### Example 

```
const params = {
  clientId: [Client ID you get on Google API Console],
  redirectUrl: [Redirect URL Google OAuth gives access token],
  scope: [Scope you set on Google API Console],
}

const stellaria = new Stellaria(params);

```

#### Stellaria(params: JSON, name: string)
You can select upload service using Stellaria but you can select only Google Cloud Storage on current latest version.
If you set name, the following code is a sample code.

##### Example

```
const params = {
  clientId: [Client ID you get on Google API Console],
  redirectUrl: [Redirect URL Google OAuth gives access token],
  scope: [Scope you set on Google API Console],
}

const stellaria = new Stellaria(params, "GCP");

```

## Method


# GCS
GCS is an API which connects between your application and Google Cloud Platform.

# ToolBox
`ToolBox` is an API which includes toolkit.

## Constructor
### Arguments
This has no argument.
```
ToolBox();
```

### Usage
#### ToolBox()
##### Example
```
const toolBox = new ToolBox();
```

## Method
### extoMime(extension: string)
`extoMime` converts extension into MIME type.

#### [JSDoc](https://jsdoc.app/index.html)

* @param {string} extension - Extension name such as "png", "jpg" and "html"
* @returns {string} MIME type