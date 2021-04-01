## Creating a Service in 4 steps

### The service implementation is made simple by extending the 'com.openwebserver.services.Objects.Service' class

#### What do you need
1. Path for your service

## Example
In this example we will create a service, that answer a request on path "/myservice/test" 

### Step 1 Create a service class called 'MyService.java'

```java
import com.openwebserver.core.Content.Code;
import com.openwebserver.core.Objects.Request;
import com.openwebserver.core.Objects.Response;
import com.openwebserver.services.Annotations.Route;
import com.openwebserver.services.Objects.Service;

public class MyService extends Service {

    public MyService() {
        super("/myservice");
    }
}
```

### Step 2 Create a method 'test'

Pay Attention: This method needs to accept a Request as parameter and return a Response

```java 
public Response test(Request request)
```

#### Result Step 2


```java
import com.openwebserver.core.Content.Code;
import com.openwebserver.core.Objects.Request;
import com.openwebserver.core.Objects.Response;
import com.openwebserver.services.Annotations.Route;
import com.openwebserver.services.Objects.Service;

public class MyService extends Service {

    public MyService() {
        super("/myservice");
    }

    
    public Response test(Request request){
        
    }

}
```
## Step 3 Adding Route annotation

A Route annotation is the definition of your url that will call your method.
The annotation is written as the example below.

```java 
@Route(path = "/test", method = Method.GET)
```

This annotation says to the webserver on which path on the **uri** you want the method to be called, and with which **method** (HTTP Method) you want to accept.

**uri** = "/[SERVICE_PATH]/[PATH]"

for this example the following parameters are chosen<br>
<br>
_service path_: /myservice<br>
_path_: /test<br>
_method_: GET<br>

this results in the following **uri**<br>
<br>
**uri** = "/myservice/test"

#### Result Step 3 adding Route Annotion

```java
import com.openwebserver.core.Content.Code;
import com.openwebserver.core.Objects.Request;
import com.openwebserver.core.Objects.Response;
import com.openwebserver.services.Annotations.Route;
import com.openwebserver.services.Objects.Service;

public class MyService extends Service {

    public MyService() {
        super("/myservice");
    }

    @Route(path = "/test", method = Method.GET)
    public Response test(Request request){
        
    }

}
```

## Step 4 Adding Route annotation
We are almost finished. The only thing we need to add is the response.
The response can be simple or as advanced as you want.
For this example we will return 
```java
"helloworld" 
``` 
as plain text.
We can accomplish this by using the Response class. 
We can use the method as seen below.
```java 
Response.simple(Object o) /* <-- Accepts various data types look at supported Response types for more info */
``` 

```java
Response.simple("helloworld");
``` 
This method will create a response object and will format this response so the server can send this to the browser.

#### Result Step 4 adding Route Annotion

```java
import com.openwebserver.core.Content.Code;
import com.openwebserver.core.Objects.Request;
import com.openwebserver.core.Objects.Response;
import com.openwebserver.services.Annotations.Route;
import com.openwebserver.services.Objects.Service;

public class MyService extends Service {

    public MyService() {
        super("/myservice");
    }

    @Route(path = "/test", method = Method.GET)
    public Response test(Request request){
        return Response.simple("helloworld");
    }

}
```

# FINALE 🥇 

If your done you can test the result in the following manner.


```java
import com.openwebserver.core.Domain;
import com.openwebserver.core.WebServer;
import com.openwebserver.core.Routing.Router;  //<-- Optional for debugging

public class Main {

    public static void main(String[] args) {
        new WebServer().addDomain(
                new Domain()
                    .addHandler(new MyService())
        ).start();
        Router.print(); //<-- Optional for debugging
    }
}
```

for debugging you can add the following line
```java
Router.print();
```
Also make sure you import this class
```java
import com.openwebserver.core.Routing.Router;
```

if you add the lines mentioned above and run the program you will see the following console output.
this means the server is running and advertising the route on 'http://localhost:80/myservice/test'

```bash
=================ROUTES=================
DOMAIN:	http://localhost:80
	ROUTE:http://localhost:80/myservice/test
		[GET]
========================================
```









