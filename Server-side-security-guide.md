## Declaratively securing the GraphQL endpoint
If you want to secure your GraphQL endpoint, you can do so using the standard declarative mechanisms available in WildFly. A very crude example for inspiration:

WEB-INF/web.xml:
```
<web-app>
    <security-constraint>
        <web-resource-collection>
            <web-resource-name>graphql</web-resource-name>
            <url-pattern>/graphql</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>users</role-name>
        </auth-constraint>
    </security-constraint>
    <security-role>
        <description>The role that is required to log in</description>
        <role-name>users</role-name>
    </security-role>
    <login-config>
        <auth-method>BASIC</auth-method>
        <realm-name>UDomain</realm-name>
    </login-config>
</web-app>
```

WEB-INF/jboss-web.xml:
```
<jboss-web>
    <security-domain>UDomain</security-domain>
</jboss-web>
```

Setting up the security domain - using the WildFly CLI:
```
/subsystem=elytron/http-authentication-factory=example-http-auth:add(http-server-mechanism-factory=global,security-domain=ApplicationDomain,mechanism-configurations=[{mechanism-name=BASIC}])
/subsystem=undertow/application-security-domain=UDomain:add(http-authentication-factory=example-http-auth)
```

## Programmatic security
Currently, we don't integrate GraphQL with Jakarta EE security (you can't inject a `javax.security.enterprise.SecurityContext` in a GraphQL endpoint), that is on the roadmap.
If you need programmatic access to the user credentials, you may use the Elytron API inside your endpoint:

```
import org.wildfly.security.auth.server.SecurityDomain;
import org.wildfly.security.auth.server.SecurityIdentity;
(...)
SecurityIdentity identity = SecurityDomain.getCurrent().getCurrentSecurityIdentity();
// inspect the identity object
```