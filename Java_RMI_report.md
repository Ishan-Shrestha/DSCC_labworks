# Lab Report: Implementation of Remote Method Invocation (RMI) Based Calculator Using Java

## Lab 1: Implementation of a Distributed Calculator Application Using Java Remote Method Invocation (Java RMI)

## Objective

The main objectives of this laboratory experiment are:

- To understand the concept of distributed objects and Remote Method Invocation (RMI).
- To study the architecture and working mechanism of Java RMI.
- To implement a client-server application using Java RMI.
- To perform arithmetic operations such as addition, subtraction, multiplication, and division remotely.
- To understand how a client invokes methods of an object located on a remote server.
- To handle exceptions, particularly division by zero, in a distributed application.

## Theory

### Distributed Objects

Distributed objects are objects that can be accessed and used by applications running on different computers connected through a network. They allow different applications to communicate and exchange information by invoking methods on objects located in separate processes or machines.

In a distributed object system, the client does not need to know the internal implementation of the remote object. It only needs to know the interface through which the object can be accessed.

Characteristics of distributed objects:

- They support communication between different computers.
- They allow remote method invocation.
- They provide abstraction by hiding network communication details.
- They enable resource sharing and distributed processing.
- They support client-server architecture.

### Remote Method Invocation (RMI)

Remote Method Invocation (RMI) is a mechanism that allows an object running in one Java Virtual Machine (JVM) to invoke methods of an object running in another JVM.

RMI enables communication between Java applications over a network. It makes remote method calls similar to local method calls by handling the communication process internally.

Main components of RMI:

1. Remote Interface: Defines the methods that can be accessed remotely. It extends the `Remote` interface.
2. Remote Object: Implements the remote interface and provides the actual functionality.
3. RMI Registry: Acts as a naming service where remote objects are registered and located.
4. RMI Server: Creates and registers the remote object.
5. RMI Client: Looks up the remote object and invokes its methods.

### Java RMI

Java Remote Method Invocation (Java RMI) is an API provided by Java that allows objects in different JVMs to communicate with each other.

Java RMI provides a framework for developing distributed applications using Java. It uses object serialization and network communication to exchange method arguments and return values between clients and servers.

Working mechanism of Java RMI:

1. The server implements a remote interface.
2. The server creates an instance of the remote object.
3. The remote object is registered with the RMI Registry.
4. The client searches for the remote object using its registered name.
5. The client obtains a reference to the remote object.
6. The client invokes remote methods.
7. The server executes the requested methods and sends the results back to the client.

In this experiment:

- The remote interface is RmiServerIntf.java.
- The server implementation is RmiServer.java.
- The client application is RmiClient.java.
- The service name registered in the RMI Registry is CalculatorService.
- The RMI Registry uses port 1099.

## Source Code

### RmiServerIntf.java

This file defines the remote interface containing the arithmetic operations that can be invoked by the client.

java

```java
import java.rmi.Remote;
import java.rmi.RemoteException;

public interface RmiServerIntf extends Remote {
    int add(int a, int b) throws RemoteException;
    int subtract(int a, int b) throws RemoteException;
    int multiply(int a, int b) throws RemoteException;
    int divide(int a, int b) throws RemoteException;
}
```

### RmiServer.java

This file implements the remote interface and provides the actual implementation of arithmetic operations. It also creates the RMI Registry and registers the calculator service.

java

```java
import java.rmi.Naming;
import java.rmi.RemoteException;
import java.rmi.registry.LocateRegistry;
import java.rmi.server.UnicastRemoteObject;

public class RmiServer extends UnicastRemoteObject implements RmiServerIntf {

    public RmiServer() throws RemoteException {
        super();
    }

    public int add(int a, int b) throws RemoteException {
        return a + b;
    }

    public int subtract(int a, int b) throws RemoteException {
        return a - b;
    }

    public int multiply(int a, int b) throws RemoteException {
        return a * b;
    }

    public int divide(int a, int b) throws RemoteException {
        if (b == 0) {
            throw new RemoteException("Cannot divide by zero");
        }
        return a / b;
    }

    public static void main(String args[]) {
        try {
            System.out.println("RMI server started");

            LocateRegistry.createRegistry(1099);
            System.out.println("Java RMI registry created.");

            RmiServer obj = new RmiServer();
            Naming.rebind("//localhost/CalculatorService", obj);
            System.out.println("Calculator service bound in registry");
        } catch (Exception e) {
            System.err.println("RMI server exception: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

### RmiClient.java

This file represents the client application. It looks up the remote calculator service, accepts two numbers from the user, and invokes the arithmetic methods on the remote server.

java

```java
import java.rmi.Naming;
import java.util.Scanner;

public class RmiClient {
    public static void main(String args[]) {
        try {
            RmiServerIntf obj = (RmiServerIntf) Naming.lookup("//localhost/CalculatorService");

            Scanner scanner = new Scanner(System.in);

            System.out.print("Enter the first number: ");
            int a = scanner.nextInt();

            System.out.print("Enter the second number: ");
            int b = scanner.nextInt();

            System.out.println("Addition result: " + obj.add(a, b));
            System.out.println("Subtraction result: " + obj.subtract(a, b));
            System.out.println("Multiplication result: " + obj.multiply(a, b));

            try {
                System.out.println("Division result: " + obj.divide(a, b));
            } catch (Exception e) {
                System.out.println("Division error: " + e.getMessage());
            }
        } catch (Exception e) {
            System.err.println("RMI client exception: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

## Output

### Server Output

After executing the `RmiServer.java` file, the following output is displayed:

text

```text
RMI server started
Java RMI registry created.
Calculator service bound in registry
```

### Client Output

After starting the server, execute the client program and enter two numbers.

Sample Input:

text

```text
Enter the first number: 20
Enter the second number: 10
```

Sample Output:

text

```text
Addition result: 30
Subtraction result: 10
Multiplication result: 200
Division result: 2
```

### Output for Division by Zero

If the second number is zero, the program handles the exception and displays an error message.

Sample Input:

text

```text
Enter the first number: 20
Enter the second number: 0
```

Sample Output:

text

```text
Addition result: 20
Subtraction result: 20
Multiplication result: 0
Division error: Cannot divide by zero
```

### Steps to Execute the Program

1. Save all three Java files in the same directory:
   - RmiServerIntf.java
   - RmiServer.java
   - RmiClient.java
2. Compile all Java files:

bash

```bash
javac RmiServerIntf.java RmiServer.java RmiClient.java
```

3. Start the RMI server:

bash

```bash
java RmiServer
```

4. Open another terminal and execute the client:

bash

```bash
java RmiClient
```

5. Enter two integer values when prompted to perform the arithmetic operations.

Note: The provided program uses localhost, so both the server and client must run on the same computer. For communication between different computers, the server's network hostname or IP address must be used instead.

## Discussion

In this experiment, a distributed calculator application was successfully implemented using Java Remote Method Invocation (RMI).

The application follows the client-server architecture, where the server provides arithmetic services and the client accesses those services remotely.

The RmiServerIntf.java file defines the remote interface, which extends the Remote interface and declares four arithmetic methods: addition, subtraction, multiplication, and division.

The RmiServer.java file implements the remote interface and extends UnicastRemoteObject. It creates the RMI Registry on port 1099 and registers the remote object using the service name CalculatorService.

The RmiClient.java file uses Naming.lookup() to locate the registered remote object. After obtaining its reference, the client invokes the remote methods and displays the returned results.

The experiment demonstrates the following important concepts:

- Remote Communication: The client can invoke methods provided by the server through RMI.
- Interface-Based Communication: The client communicates with the server through a common remote interface.
- RMI Registry: The registry helps the client locate the remote object.
- Exception Handling: The program handles errors such as division by zero and remote communication failures.
- Code Reusability: The server-side arithmetic operations can be accessed by different clients without duplicating the implementation.

One limitation of this implementation is that it uses localhost, meaning the client and server communicate within the same computer. However, the application can also be extended to communicate across different computers connected through a network.

## Conclusion

In conclusion, this laboratory experiment successfully demonstrated the implementation of a distributed calculator application using Java Remote Method Invocation (RMI).

Through this experiment, the concepts of distributed objects, remote interfaces, remote objects, and RMI Registry were studied and implemented.

The client successfully accessed the server's remote methods to perform addition, subtraction, multiplication, and division. Exception handling was also implemented to prevent division by zero and manage communication errors.

Thus, the experiment provided practical knowledge of Java RMI and demonstrated how distributed Java applications can communicate and share services using remote method invocation.
