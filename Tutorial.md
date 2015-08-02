# New Project From Archetype
```
mvn archetype:generate                                  \
  -DarchetypeGroupId=black.door                         \
  -DarchetypeArtifactId=net.http.server-archetype       \
  -DarchetypeVersion=RELEASE                            \
  -DgroupId=<my.groupid>                                \
  -DartifactId=<my-artifactId>
```
# Create Controllers
See the [Creating Controllers](https://github.com/blackdoor/http.server/wiki/Creating-Controllers) page.
# Add Filters
Filters run either before or after an HTTP request is handled.  
Add filters to a method with annotations like this:
```java
@PreFilter(MyFilter.class)
public HttpResponse put(String... params){
    ...
}
```
`@PreFilter` indicates the filter should run before the method is called, `@PostFilter` indicates the filter should run after the method returns. You can use multiple pre and post filters on one method.
The annotation has a parameter which specifies a class which extends `Fitler`. Subclasses of `Filter` implement the `filter()` method which returns an HttpResponse.
##### PreFilter
Since pre-filters run before the request is handled, they typically don't generate a response and thus return `null`. However if the filter determines something is wrong with the request it can return a `HttpResponse` which will be sent back to the client immediately. If the filter returns non-`null`, no other filters will run and the filtered method will not be called.
##### PostFilter
Since post filters run after the request is handled, a response has already been created by the method. Access the request and response using `getContext()`. If a post filter returns `null` the response will not be modified. If a post filter returns a `HttpResponse` then that will become the new response. If the filter returns non-`null` other filters will run, the response they recieve from `getContext()` will be the one returned by the previous filter (if the previous filter did not return `null`).
#### Filtering Entire Path
Filter annotations can be added to controller classes! This will cause the filters to run for any and all methods in that class.
# Modify Config
# Start Server
When creating the archetype, a file `start-server.sh` should have been created. Running this will cause maven to package and run the server.  
By default `Main` is the class to run, this can be changed by modifying the configuration of the `exec-maven-plugin` plugin in your `pom.xml`.