<p align="center"><img src="web/web-frontend/src/images/logo.png" alt="Castle Mock"></p>

# Castle Mock

> [!CAUTION]
> The upstream Castle Mock project was archived in July 2025. Its maintainers ended releases, including security fixes.
> See the [upstream deprecation notice](https://github.com/castlemock/castlemock/blob/master/DEPRECATION.md).

## About

Castle Mock simulates REST APIs and SOAP web services for integration and system tests. Create mocks in the web UI or
import WSDL, WADL, Swagger and RAML definitions. Mocked resources can return static, random or sequential responses.
Forwarded responses can be recorded and reused as mocks. Run this fork on loopback or an isolated test network.

## Build and run locally

Build with JDK 25 and Maven. The frontend module installs its pinned Node.js and Yarn versions through Maven.
The `deploy` module packages an executable Spring Boot JAR with embedded Tomcat.

```bash
mvn clean package
java -jar deploy/target/castlemock.jar --server.address=127.0.0.1
```

Open `http://localhost:8999/` after startup. The fork uses port `8999` and the root context path, as defined in
[`application.properties`](deploy/src/main/resources/application.properties).

On a fresh local instance, sign in with `admin` as both username and initial password, then change the password in the
user profile. The file repository persists users, configuration and projects in `${user.home}/.castlemock` by default.

## Documentation

The [upstream wiki](https://github.com/castlemock/castlemock/wiki) explains SOAP and REST project workflows.
The local build and launch steps above apply to this fork.

## License

Castle Mock is distributed under the [Apache License 2.0](LICENSE). See the [third-party notices](LICENSE-3RD-PARTY)
for bundled components.
