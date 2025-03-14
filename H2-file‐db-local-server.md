# H2 Local execution as Server

## Execution arguments

Command: `java -cp h2-2.2.224.jar org.h2.tools.Server -tcp -tcpAllowOthers -baseDir home/albert/MyProjects/DataBase/userBorrowBook`

**What it does?**

This explicitly runs the org.h2.tools.Server class from the H2 JAR using the classpath (-cp), starting an H2 TCP server.

Behavior:

- `tcp`: Starts the **TCP server** (default port 9092).
- `tcpAllowOthers`: Allows **external processes** (e.g., your Spring Boot app or tests) to connect to the server.
- `baseDir` `/home/albert/MyProjects/DataBase/userBorrowBook`: Sets the **base directory** for database files, so your database (userBorrowBook-joinentity-unidirectional.db) will be accessed/created in this directory.
- `-cp` h2-1.4.198.jar: This sets the **classpath** (-cp) to include the H2 database JAR file. It tells Java where to find the necessary classes.
- org.h2.tools.**Server**: This is the main class of the H2 database `server` that will be executed.
- Does not start the web server or open the H2 console unless you add -web or `-webAllowOthers`.
- `Use Case`: Ideal for running an H2 server and a Spring Boot application or tests can connect to programmatically via JDBC (e.g., jdbc:h2:tcp://localhost:9092:...).
- `Version`: Uses H2 version 2.2.224 (older than the first command’s version).





| **Aspect**               | **java -jar h2-2.3.232.jar**                          | **java -cp h2-2.2.224.jar org.h2.tools.Server -tcp -tcpAllowOthers -baseDir ...**                     |
|--------------------------|------------------------------------------------------|---------------------------------------------------------------------------------------------|
| **Execution Method**     | Runs JAR as executable (default entry point)         | Runs specific `Server` class via classpath                                                  |
| **Default Server**       | Web server (port 8082)                               | TCP server (port 9092)                                                                      |
| **Web Console**          | Yes, opens browser at `http://localhost:8082`        | No, unless `-web` is added                                                                  |
| **TCP Server**           | No, unless `-tcp` is added                           | Yes, enabled by `-tcp`                                                                      |
| **Base Directory**       | Not specified (defaults to current dir)              | Explicitly set to `/home/albert/MyProjects/DataBase/userBorrowBook`                         |
| **Version**              | 2.3.232 (newer)                                      | 2.2.224 (older)                                                                             |
| **Use Case**             | Interactive DB management                            | Programmatic DB access (e.g., Spring Boot)                                                  |
| **Recommendation for Your Use Case** | Less suitable for Spring Boot testing due to lack of TCP by default | Preferred for your Spring Boot test with TCP and explicit base directory control |

## -baseDir is necessary?

-baseDir is necessary?
No, but ... you must use relative path. Why? I do not know, yet.

When you execute the H2 created instance publish:

```bash
TCP server running at tcp://127.0.1.1:9092 (others can connect)
Web Console server running at http://127.0.1.1:8082 (others can connect)
```

So, application.properties must point to his direction:

`spring.datasource.url=jdbc:h2:tcp://127.0.1.1:9092/~/MyProjects/DataBase/userBorrowBook/userBorrowBook-joinentity-unidirectional.db
`

`application.properties` : 
[src/main/resources/application.properties](https://github.com/AlbertProfe/userBorrowBook/blob/4c8c0017c50ddb1b218c5307826681c6859b45b3/src/main/resources/application.properties)

![2025-03-13_17-45](https://github.com/user-attachments/assets/6b23d418-d177-427a-ba01-255021c8ec62)

## Download H2 Jar

[Platform-Independent Zip](https://github.com/h2database/h2database/releases/download/version-2.3.232/h2-2024-08-11.zip) (SHA1 checksum: 3723f1c0cd4eae43780c7302bbbc8064a547a11e)

## Mono and Multi Connection

![2025-03-14_13-02](https://github.com/user-attachments/assets/6bf474c8-bfa9-48fd-adbf-938deb6c2fa3)
![2025-03-14_13-11](https://github.com/user-attachments/assets/bcac8721-0bc2-401c-9348-33c42e538f4b)
![2025-03-14_13-11_1](https://github.com/user-attachments/assets/b8961c4a-e954-4cc2-a2ea-1ddccdf2f654)

Be careful with this tricky pitfalls:

- Ip: `127.0.1.1:9092`
- Do not use absolute paths but **relative paths**
- Do not use -baseDir