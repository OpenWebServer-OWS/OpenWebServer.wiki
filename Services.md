# Services

## Creating a Service

### The service implementation is made simple by extending the 'com.openwebserver.services.Objects.Service' class

#### What do you need
1. Path for your service

## Example
In this example we will create a service, that answer a response on path "/myservice/test" 

### Step 1 Create a service class called 'MyService.java'

```java
import com.openwebserver.core.Content.Code;
import com.openwebserver.core.Objects.Request;
import com.openwebserver.core.Objects.Response;
import com.openwebserver.services.Annotations.Route;
import com.openwebserver.services.Objects.Service;

public class MyService extends Service {

    public MyService(String path) {
        super(path);
    }
}
```

### Step 2 Create a method 'test'

WARNING: This method needs to accept a Response as parameter and return a Response

```java
import com.openwebserver.core.Content.Code;
import com.openwebserver.core.Objects.Request;
import com.openwebserver.core.Objects.Response;
import com.openwebserver.services.Annotations.Route;
import com.openwebserver.services.Objects.Service;

public class MyService extends Service {

    public MyService(String path) {
        super(path);
    }

    @Route(path = "/test", method = Method.GET)
    public Response test(Request request){
        return Response.simple(Code.Ok);
    }

}
```

