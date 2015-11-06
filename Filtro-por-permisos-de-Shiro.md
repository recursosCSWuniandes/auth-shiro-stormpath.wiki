# Introducción
La integración de Shiro con Stormpath permite el uso de permisos para realizar la autorización a las diferentes URLs en la aplicación.

Un permiso es un identificador de alguna acción que puede realizar un usuario. Los permisos pueden asignarse tanto a usuarios como a grupos. Cuando los permisos son asignados a un grupo, todos los usuarios de dicho grupo heredan dichos permisos.

Los permisos en Shiro se definen como String y pueden separar con dos puntos (`:`):

Ejemplo de permisos:

Permiso|Descripción
:--:|:--:
`book:read`|Permiso para leer entidad libros
`editorial:read,create`|Permiso para leer y crear editoriales
`review:update,delete`|Permiso para actualizar y borrar reviews
`author:*`|Todos los permisos sobre la entidad author
`*`|Todos los permisos

Aunque los permisos pueden definirse con el nombre y acción que se desee, lo recomendado es usar sustantivos correspondientes a entidades sobre las cuales se puedan realizar acciones. El usar las acciones por defecto ilustradas en el ejemplo anterior tiene como ventaja el poder utilizar filtros de Shiro tales como HttpMethodPermissionFilter.

# Definición de permisos en Stormpath
Para poder utilizar la autorización a través de permisos, es necesario definir en cada grupo o usuario, el conjunto de permisos que posee. Esto se logra de dos maneras: A través de código java o directamente en la interfaz web de Stormpath.

Para asignar los permisos de manera programática, se puede basar en la documentación presentada en la [Wiki][wiki-stormpath] del plugin.

Para asignar los permisos desde la interfaz web de Stormpath, se debe crear en la sección `Custom Data` un array con el nombre `apacheShiroPermissions`. Dentro de este array se debe crear como String cada uno de los permisos a añadir:

## Ejemplo de permisos en Stormpath

```json
{
    "apacheShiroPermissions": [
        "book:*",
        "editorial:read,create,update"
    ]
}
```

# Filtro REST
Una vez establecidos los permisos para los usuarios, es necesario establecer en `shiro.ini` los permisos requeridos para acceder a las respectivas URL.

Para esto, se usa un filtro de Shiro llamado [`HttpMethodPermissionFilter`][rest-filter]. Este filtro permite mapear los métodos HTTP a acciones. Por ejemplo, consideremos la siguiente línea en `shiro.ini`:

```
[urls]
/editorials/** = rest[editorial]
```

Con dicha configuración, se crea un filtro que, al realizar una petición `GET`, exige que el usuario conectado tenga el permiso `editorial:read`. Igualmente, para una petición `POST` se requiere el permiso `editorial:create`, para una petición `PUT` se necesita el permiso `editorial:update` y para una petición `DELETE` se necesita el permiso `editorial:delete`. Asumiendo que el usuario conectado tiene asignados los permisos ilustrados en el ejemplo de permisos en Stormpath, Shiro no le permitiría completar una solicitud con método `DELETE`.

Sin embargo, el filtro rest de Shiro redirige al usuario a la página de login cuando niega el acceso a un recurso. Por esta razón creamos una extensión de este filtro para personalizar el comportamiento al rechazar una petición. Esto se realiza con la clase `RestFilter`.

Para usar este filtro con Shiro basta con asignarle un nombre en shiro.ini y asignarlos a los recursos deseados:

```
[main]
restFilter = co.edu.uniandes.csw.auth.filter.RestFilter

[urls]
/editorials/** = restFilter[editorial]
```

De esta manera, cuando un usuario sea negado el acceso a un recurso, Shiro retornará el estado `403 - Forbidden`.

[wiki-stormpath]:https://github.com/stormpath/stormpath-shiro/wiki
[rest-filter]:http://shiro.apache.org/static/latest/apidocs/org/apache/shiro/web/filter/authz/HttpMethodPermissionFilter.html