# Introduction
The purpose of this wiki is to clarify the policy of test in order to make a test case.

# How to Make The Test Case? (The Policy and Flow for Test)
We make the test case by following the steps below.
  
1. Equivalence partitioning
2. Boundary value analysis
3. All-pairs testing (Pairwise testing)\*
\* If the module to be tested has too many input combination.  
  
# The Test Case
This chapter lists the test case for each module(class and method).
  
## Stellaria
### Constructor
```
Stellaria(params, name = "GCS");
```
#### Equivalence Partitioning
##### Valid
###### [Assumed valid parameter includes 'name']()

**INPUT**  

```
params = {
  clientId: [client ID: string],
  redirectUrl: [redirect URL: string(URL)],
  scope: [scope: string(URL)],
}
name = "GCS"
```

**OUTPUT**  
```
return Object
```
**ASSERTION**
```
OUTPUT.name === "GCS"
typeof OUTPUT.getAuth === "function"
typeof OUTPUT.getAuthInfo === "function"
typeof OUTPUT.uploadFiles === "function"
```

###### [Assumed valid parameter includes no 'name']()

**INPUT**  

```
params = {
  clientId: [client ID: string],
  redirectUrl: [redirect URL: string(URL)],
  scope: [scope: string(URL)],
}
```

**OUTPUT**  
```
return Object
```

**ASSERTION**
```
OUTPUT.name === "GCS"
typeof OUTPUT.getAuth === "function"
typeof OUTPUT.getAuthInfo === "function"
typeof OUTPUT.uploadFiles === "function"
```

##### Invalid
###### [No assumed 'name' value: number, Boolean, null, undefined, BigInt, String(not "GCS"), Symbol, Object]()

**INPUT**  

```
params = {
  clientId: [client ID: string],
  redirectUrl: [redirect URL: string(URL)],
  scope: [scope: string(URL)],
}
name = [name: number, Boolean, null, undefined, BigInt, String(not "GCS"), Symbol, Object]
```

**OUTPUT**  
```
throw Error("'name' value is invalid. You must input 'GCS'")
```
**ASSERTION**
```
toThrowError("'name' value is invalid. You must input 'GCS'")
```

###### [No assumed params.clientId value: number, Boolean, null, undefined, BigInt, Symbol, Object]()

**INPUT**  

```
params = {
  clientId: [client ID: number, Boolean, null, undefined, BigInt, Symbol, Object],
  redirectUrl: [redirect URL: string(URL)],
  scope: [scope: string(URL)],
}
name = [name: string]
```

**OUTPUT**  
```
throw Error("params.clientId is invalid. You must input string value.")
```
**ASSERTION**
```
toThrowError("params.clientId is invalid. You must input string value.")
```

###### [No assumed params.redirectUrl value: number, Boolean, null, undefined, BigInt, String(not URL), Symbol, Object]()

**INPUT**  

```
params = {
  clientId: [client ID: string],
  redirectUrl: [redirect URL: number, Boolean, null, undefined, BigInt, String(not URL), Symbol, Object],
  scope: [scope: string(URL)],
}
name = [name: string]
```

**OUTPUT**  
```
throw Error("params.redirectUrl is invalid. You must input string value which is URL.")
```
**ASSERTION**
```
toThrowError("params.redirectUrl is invalid. You must input string value which is URL.")
```

###### [No assumed params.scope value: number, Boolean, null, undefined, BigInt, String(not URL), Symbol, Object]()

**INPUT**  

```
params = {
  clientId: [client ID: string],
  redirectUrl: [redirect URL: string(URL)],
  scope: [scope: number, Boolean, null, undefined, BigInt, String(not URL), Symbol, Object],
}
name = [name: string]
```

**OUTPUT**  
```
throw Error("params.scope is invalid. You must input string value which is URL.")
```
**ASSERTION**
```
toThrowError("params.scope is invalid. You must input string value which is URL.")
```

#### Boundary Value Analysis


### getAuth
#### Equivalence Partitioning
#### Boundary Value Analysis
### getAuthInfo
#### Equivalence Partitioning
#### Boundary Value Analysis
### uploadFiles
#### Equivalence Partitioning
#### Boundary Value Analysis


## GCS
### Constructor
```
GCS(params)
```
#### Equivalence Partitioning
##### Valid
###### [Assumed valid parameter]()
  
**INPUT**  
```
params = {
  clientId: [client ID: string],
  redirectUrl: [redirect URL: string(URL)],
  scope: [scope: string(scope URL)*],
}
```
\* [scopes list](https://cloud.google.com/storage/docs/authentication)  

**OUTPUT**  
```
return Object
```

**ASSERTION**  
```
    expect(typeof OUTPUT.oauthSignIn).toBe("function");
    expect(typeof OUTPUT.uploadFiles).toBe("function");
    expect(typeof OUTPUT.getAccessToken).toBe("function");
    expect(OUTPUT.info).toBe(params);
    expect(OUTPUT.accessToken).toBeNull();
```
  
##### Invalid
###### [Invalid input parameter, params.clientId is : number, Boolean, null, undefined, BigInt, Symbol, Object]()
  
**INPUT**  
```
params = {
  clientId: [client ID: number, Boolean, null, undefined, BigInt, Symbol, Object],
  redirectUrl: [redirect URL: string(URL)],
  scope: [scope: string(scope URL)*],
}
```
\* [scopes list](https://cloud.google.com/storage/docs/authentication)  

**OUTPUT**  
```
throw Error("params.clientId is invalid value. You must set String value.");
```

**ASSERTION**  
```
.rejects.toThrow("params.clientId is invalid value. You must set String value.");
```

###### [Invalid input parameter, params.redirect is : number, Boolean, null, undefined, BigInt, Symbol, String(not URL), Object]()
  
**INPUT**  
```
params = {
  clientId: [client ID: string],
  redirectUrl: [redirect URL: number, Boolean, null, undefined, BigInt, Symbol, String(not URL), Object],
  scope: [scope: string(scope URL)*],
}
```
\* [scopes list](https://cloud.google.com/storage/docs/authentication)  

**OUTPUT**  
```
throw Error("params.redirectUrl is invalid value. You must set string value which is an URL.");
```

**ASSERTION**  
```
.rejects.toThrow("params.redirectUrl is invalid value. You must set string value which is an URL.");
```

###### [Invalid input parameter, params.scope is : number, Boolean, null, undefined, BigInt, Symbol, String(not scope URL\*, not URL), Object]()
  
\* [scopes list](https://cloud.google.com/storage/docs/authentication)  
  
**INPUT**  
```
params = {
  clientId: [client ID: string],
  redirectUrl: [redirect URL: string(URL)],
  scope: [scope: number, Boolean, null, undefined, BigInt, Symbol, String(not scope URL, not URL), Object],
}
```

**OUTPUT**  
```
throw Error("params.scope is invalid value. You must set string value which is a URL in scopes. A list of scopes is in https://cloud.google.com/storage/docs/authentication .");
```

**ASSERTION**  
```
.rejects.toThrow("params.scope is invalid value. You must set string value which is a URL in scopes. A list of scopes is in https://cloud.google.com/storage/docs/authentication .");
```

#### Boundary Value Analysis
### oauthSignIn
#### Equivalence Partitioning
#### Boundary Value Analysis
### getAccessToken
#### Equivalence Partitioning
#### Boundary Value Analysis
### uploadFiles
#### Equivalence Partitioning
#### Boundary Value Analysis