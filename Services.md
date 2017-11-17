| Service | Description |
| ------- | ----------- |
| [AuthenticationService](https://github.com/jimmynguyen/tracker/wiki/Services/#authentication-service) | Logs the user in or out of the application  |
| [DatabaseService](https://github.com/jimmynguyen/tracker/wiki/Services/#database-service)             | Makes all requests to the Firebase database |
| DialogService         | Shows or hides a dialog                     |
| [NavigationService](https://github.com/jimmynguyen/tracker/wiki/Services/#navigation-service)         | Redirects users                             |

# Authentication Service

## `isLoggedIn()`
The `isLoggedIn()` function return whether or not the user is logged in. Whether or not the user is logged in is dependent on whether or not the browser cookies contain an object representing the user.

### Syntax
```javascript
isLoggedIn()
```

#### Parameters
None

#### Return value
A boolean representing whether or not the user is logged in.

## `login()`
The `login()` function checks if the input credentials are valid. If the credentials are valid, an object representing the user will be saved in the browser cookies.

### Syntax
```javascript
login(emailOrUsername, password)
```

#### Parameters
`emailOrUsername`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A string representing the email or username for the user's account.

`password`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A string representing the password for the user's account.

#### Return value
A boolean representing whether or not the input credentials were valid.

## `logout()`
The `logout()` function clears the object representing the user from the browser cookies, effectively logging the user out of the application.

### Syntax
```javascript
logout()
```
#### Parameters
None

#### Return value
None

# Database Service

## `getCategories()`
The `getCategories()` function saves an array of categories to the input field in the input scope.

### Syntax
```javascript
getCategories(scope, field)
```

#### Parameters
`scope`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
An object representing the scope of the controller that made the call the service.

`field`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A string representing the field in the scope to save the array of categories to.

#### Return value
None

## `getCategoryById()`
The `getCategoryById()` function saves an object representing the category to the input field in the input scope.

### Syntax
```javascript
getCategoryById(scope, field, category_id)
```

#### Parameters
`scope`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
An object representing the scope of the controller that made the call the service.

`field`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A string representing the field in the scope to save the object representing the category.

`category_id`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A number representing the id of the category to save to the input field in the input scope.

#### Return value
None

## `getEntryById()`
The `getEntryById()` function saves an object representing the entry to the input field in the input scope.

### Syntax
```javascript
getEntryById(scope, field, entry_id)
```

#### Parameters
`scope`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
An object representing the scope of the controller that made the call the service.

`field`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A string representing the field in the scope to save the object representing the category.

`entry_id`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A number representing the id of the entry to save to the input field in the input scope.

#### Return value
None

# Navigation Service

## `goToCategory()`
The `goToCategory()` function redirects the user to `/category/:categoryId`.

### Syntax
```javascript
goToCategory(categoryId)
```

#### Parameters
`categoryId`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A number representing the id of the category to view.

#### Return value
None

## `goToEntry()`
The `goToEntry()` function redirects the user to `/category/:categoryId/entry/:entryId`.

### Syntax
```javascript
goToEntry(categoryId, entryId)
```

#### Parameters
`categoryId`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A number representing the id of the category of the entry to view.

`entryId`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
A number representing the id of the entry to view.

#### Return value
None

## `goToHome()`
The `goToHome()` function redirects the user to `/home`.

### Syntax
```javascript
goToHome()
```

#### Parameters
None

#### Return value
None

## `goToLogin()`
The `goToLogin()` function redirects the user to `/login`.

### Syntax
```javascript
goToLogin()
```

#### Parameters
None

#### Return value
None