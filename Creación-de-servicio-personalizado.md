La librería AuthService incluye una implementación de un servicio REST 
[`AuthService`](https://github.com/recursosCSWuniandes/auth-shiro-stormpath/blob/master/src/main/java/co/edu/uniandes/csw/auth/service/AuthService.java) para realizar las tareas de registro, inicio de sesión y finalización de sesión. Dicha implementación actualmente no ofrece mecanismos para extender dicha funcionalidad, razón por la cual si se desea añadir comportamiento personalizado, es necesario extender la clase a través de herencia. A continuación el ejemplo de cómo sería una clase que herede de `AuthService`

```java
package custom.package;

import co.edu.uniandes.csw.auth.service.AuthService;

@Path("/users")
@Consumes(MediaType.APPLICATION_JSON)
@Produces(MediaType.APPLICATION_JSON)
public class MyAuthService extends AuthService {

    @Path("/login")
    @POST
    @Override
    public Response login(UserDTO user) {
        ...
    }

    @Path("/logout")
    @GET
    @Override
    public Response logout() {
        ...
    }

    @Path("/currentUser")
    @GET
    @Override
    public Response getCurrentUser() {
        ...
    }

    @Path("/register")
    @POST
    @Override
    public Response setUser(UserDTO user) {
        ...
    }

    @Path("delete/{username}")
    @DELETE
    @Override
    public void deleteAccount(@PathParam("username") String username) {
        ...
    }
}
```

Tener en cuenta que si el valor en `@Path` de esta clase es el mismo que el de AuthService, y ambas se registran para el despliegue en Jersey, habrá conflictos por ambigüedad. Para evitar esto, no incluir el paquete de servicios de AuthService en la aplicación Jersey:

```java
package co.edu.uniandes.csw.bookbasico.services;

import org.glassfish.jersey.server.ResourceConfig;
import javax.ws.rs.ApplicationPath;

@ApplicationPath("webresources")
public class RestConfig extends ResourceConfig {

    public RestConfig() {
        packages("co.edu.uniandes.csw.bookbasico.services");
        packages("co.edu.uniandes.csw.bookbasico.providers");
        //packages("co.edu.uniandes.csw.auth.service"); //No incluir esta línea o dejarla comentada
        packages("co.edu.uniandes.csw.auth.filter");
    }
}
```