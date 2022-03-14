# Stellaria

`Stellaria` class is an entry point to your application or service.

## Constructor

```
Stellaria(params, name = "GCS");
```

### [JSDoc](https://jsdoc.app/index.html)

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
`Stellaria` class is an entry point to your application or service.

### getAuth()
`getAuth` provide auth page to each storage service.

#### [JSDoc](https://jsdoc.app/index.html)
No params and returns

### getAuthInfo()
`getAuthInfo` gets the information to access to storage service from redirect URL.

#### [JSDoc](https://jsdoc.app/index.html)
* @returns {JSON} Return value is JSON which includes the information to access to storage service.

### uploadFiles(fileList: Object, bucketName: string)
`uploadFiles` uploads files you selected to storage service.

#### [JSDoc](https://jsdoc.app/index.html)
* @param {Object} fileList - fileList is from <input type="file" multiple>
* @param {string} bucketName - The bucket name you will upload file to.
* @returns {JSON} - Return JSON includes file name list of each result; success or failed.

# GCS
GCS is an API which connects between your application and Google Cloud Platform.

## Constructor
```
GCS(params)
```
### [JSDoc](https://jsdoc.app/index.html)

* @param {JSON} params - Setting parameter using authorization. This must include 'clientId', 'redirectUrl' and 'scope'

### Usage
#### GCS(params: JSON)
Make new instance of GCS with params.

##### Example
```
const params = {
  clientId: [Client ID you get on Google API Console],
  redirectUrl: [Redirect URL Google OAuth gives access token],
  scope: [Scope you set on Google API Console],
}

const gcs = new GCS(params);
```

## Method
### oauthSignIn()
`oauthSignIn` gets an access token to access to Google Cloud Storage you want to upload file through OAuth2.0.  
The access token will be set to the redirect URL.

#### [JSDoc](https://jsdoc.app/index.html)
`oauthSignIn` has no params and returns.

### getAccessToken(location: Object)
`getAccessToken` gets the access token to access to Google Cloud Storage from URL string which is set to the redirect URL by Google Auth.  
It returns the access token, and sets it to an instance variable of `GCS`.  

#### [JSDoc](https://jsdoc.app/index.html)
* @param {Object} location - 'location' is set after OAuth2.0.
* @returns {string} Access token to access to Google Cloud Storage

#### Example
```
const gcs = new GCS(params);
const location = location;
const token = gcs.getAccessToken(location);
```

### uploadFiles(fileList: Object, bucketName: string, accessToken: string?)
`uploadFiles` uploads files user selected using <input type="file" multiple>.

#### [JSDoc](https://jsdoc.app/index.html)
* @param {Object} fileList - fileList is from <input type="file" multiple>
* @param {string} bucketName - The bucket name you will upload file to.
* @param {string} accessToken - The access token to access Google Cloud Storage
* @returns {JSON} "ok" has the file list that was successfully uploaded. "ng" has the file list that was failed to upload.

#### Example

```
<input type="file" id="file-upload" name="file-upload" multiple />

</body>
<script type="module">

...

const gcs = new GCS(params);

...

const files = document.getElementById("file-upload").files;
const result = await gcs.uploadFiles(files, [Bucket Name]);
</script>
```