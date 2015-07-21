blackdoor http uses regular expressions to match and parse routes. 
### Matching
When receiving a request, the server goes through the defined routes looking for a match for the path of the request. The server will use the controller associated with the first matching path it finds. It is always recommended to use as specific of a regex as possible, but in addition you should also add routes in order of decreasing specificity.  
Below are some examples of regex for highly specific paths.
* `^/array/(\d+)$` instead of `/array/(.+)` for an array collection that can only have number indices.
* `^/([^:\/\?#\[\]@!\$&'\(\)\*\+,;=]+)/([^:\/\?#\[\]@!\$&'\(\)\*\+,;=]+)$` instead of `/(.+)/(.+)`
    * The characters in the character class of the above regex are reserved characters in a URI as defined in RFC 3986.2.2 and are thus not valid to be between the separators in a path

### Path Parameters
Controller methods have a `String...` parameter to communicate URI path parameters. This string array is populated in order using the capture groups from the path regex.  
For example:
* A request with the path `/people/alice` is matched with the path regex `^/people/(\w+)$`, the path parameters are `["alice"]`
* A request with the path `/users/bob/groups/people` is matched with the path regex `^/users/(\w+)/groups/(\w+)$`, the path parameters are `["bob", "people"]`
* A request with the path `/assets/myFolder/myFile.txt` is matched with the path regex `^/assets/(.*)$`, the path parameters are `["myFolder/myFile.txt"]`
* A request with the path `/assets/myFolder/myFile.txt` is matched with the path regex `^(/assets/(.*))$`, the path parameters are `["/assets/myFolder/myFile.txt", "myFolder/myFile.txt"]`
    * Here nested capture groups are used, resulting in multiple parameters
    * This is typically not a desired behavior, so look out. If you want to access the entire path, you can use `getRequest().getUri().getPath()`