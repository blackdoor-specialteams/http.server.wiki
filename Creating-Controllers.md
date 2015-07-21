In blackdoor http controllers and routes are used to define what code should be run at a certain path for a given http method. Controllers can be created in any combination of 3 different methods. Each is explained below, in descending order of performance.
## Controller Classes Routed Programmatically
This is the highest performing and most fully featured controller. Controller classes are used by first extending the Controller class, second implementing the ControllerFactory interface (or using the BasicControllerFactory class) and finally creating a Route and adding it to the HttpServer.
#### Extending Controller
Create a new subclass of Controller and override the http verb methods of Controller (`get`, `post`, etc.). The `params` parameter is an array of the http path parameters you will define later (for example /people/{name} might be called as /people/alice and params would would have the value of `["alice"]`).
```java
public class HelloWorldController extends Controller {
    @Override
    public HttpResponse get(String... params){
        HttpResponse response = StandardResponses.OK.getResponse();
        response.setBody("Hello world".getBytes());
        return response;
    }
}
```
#### Using a ControllerFactory
##### BasicControllerFactory
For simple controllers like our `HelloWorldController` it is not necessary to implement a controller factory, we can just use the `getInstance(Class<? extends Controller>)` method in `BasicControllerFactory`.
```java
ControllerFactory helloFactory = BasicControllerFactory.getInstance(HelloWorldController.class);
```
##### Implementing ControllerFactory
More complex controllers you build may need some context or variables to operate. It is easiest to put such things in thread-safe singletons, but if that is not possible then they can be added to controllers with factories.
For example, if we wanted our `HelloWorldController` to return a custom header, it might look like this.
```java
public class HelloWorldController extends Controller {
	private Object myObject;

	public HelloWorldController(Object myObject){
		this.myObject = myObject;
	}

	@Override
	public HttpResponse get(String... params) {
		HttpResponse response = StandardResponses.OK.getResponse();
		response.setBody("Hello world".getBytes());
		response.putHeader("Some-Header", myObject.toString());
		return response;
	}
}
```
A factory for this controller could look like this.
```java
public class HelloWorldControllerFactory implements ControllerFactory{
	private Object myObject;
	public HelloWorldControllerFactory(Object myObject){
		this.myObject = myObject;
	}
	
	@Override
	public Controller manufacture() {
		return new HelloWorldController(myObject);
	}
}
```
#### Creating a Route
A `Route` is just the combination of a regular expression used to match and parse a path and a `ControllerFactory`.
##### Tips on Regex for Routes
* [regex101](https://regex101.com/) is great.
* Use the start `^` and end `$` of string anchors to prevent false matches.
    * `/hello` will match both `"/hello"` and `"/helloworld"`
    * `^/hello$` will match only `"/hello"`

Create your route and add it to the server.
```java
Route helloRoute = new Route(Pattern.compile("^/hello$"), helloFactory);
httpServer.addRoute(helloRoute);
```
That's it! Now when the server starts all requests with the path `/hello` will be handled by the HelloWorldController class.
## Controllers Defined Functionally
The quickest way to define a behavior for an endpoint is to do it functionally. The addBehavior(HttpVerb, String, HttpFunction) method of HttpServer takes, obviously a HTTP method, as well as a regex used to match the paths you want the controller to run on and a lambda describing what to do when it does run.
```java
httpServer.addBehavior(HttpVerb.GET, "^/hello/?$", (request, params)->{
        HttpResponse response = StandardResponses.OK.getResponse();
        response.setBody("Hello world".getBytes());
        return response;
    });
```
Closures can be used to add context to the route if needed.
## Controller Classes Routed with Annotations
Lastly, controllers can be created without writing any code for routing (only annotations).
The `@Controller` annotation is placed on classes and takes a String parameter which defines the regex used to match and parse the path this controller will use.  
The `@HttpMethod` annotation is placed on methods (which must have the parameters (HttpRequest, String...)) to indicate which http method the java method should run for.  
Using annotations, our hello world controller class would look like this:
```java
@Controller("^/hello$")
public class HelloController {
	@HttpMethod(HttpVerb.GET)
	public HttpResponse fn(HttpRequest request, String... params){
	    HttpResponse response = StandardResponses.OK.getResponse();
            response.setBody("Hello world".getBytes());
            return response;
	}
}
```