Welcome to the helloworld-RobertMares wiki!
Stream Buffer Java.
Usually when you make a request that request takes time to be executed, because it needs the OS to handle things, from the beginning it triggers the HDD, then network activity, and many other operations. Java developed something called buffered I/O streams, which reads the streams from the buffer, and the native input APi is called only when the buffer is empty, same thing happens with the output streams.
https://docs.oracle.com/javase/tutorial/essential/io/buffers.html 

Virtual Box.
The Java Virtual Machine is an abstraction layer between a Java application and the underlying platform. As the name implies, the JVM acts as a “virtual” machine or processor. To the bytecodes comprising the program, they are communicating with a physical machine; however, they are actually interacting with the JVM.  Bytecodes, which are interpreted by the JVM, simply call classes found in the JRE when they need to perform actions, they cannot do by themselves. Some actions, like those directed to the underlying hardware or the operating system, are performed by the JVM. Bytecodes lack functionality by themselves and need the JVM to do many tasks for them. This perceived limitation is actually an advantage. First, it allows Java programs to be very small compared to other executable programs. Second, and more importantly, it allows them to be very portable. Since each JVM is tailor-made for a specific platform, a Java program cannot run on it unless:  An appropriate JVM has been created for it, and; and that JVM has been installed on it.
https://www.dummies.com/programming/java/what-is-a-java-virtual-machine/ 

Java casting.
Casting in Java isn't magic, it's you telling the compiler that an Object of type A is actually of more specific type B, and thus gaining access to all the methods on B that you wouldn't have had otherwise. You're not performing any kind of magic or conversion when performing casting, you're essentially telling the compiler "trust me, I know what I'm doing and I can guarantee you that this Object at this line is actually an <Insert cast type here>." For example:
Object o = "str";
String str = (String)o;
The above is fine, not magic and all well. The object being stored in o is actually a string, and therefore we can cast to a string without any problems.
There's two ways this could go wrong. Firstly, if you're casting between two types in completely different inheritance hierarchies then the compiler will know you're being silly and stop you:
String o = "str";
Integer str = (Integer)o; //Compilation fails here
Secondly, if they're in the same hierarchy but still an invalid cast then a ClassCastException will be thrown at runtime:
Number o = new Integer(5);
Double n = (Double)o; //ClassCastException thrown here
This essentially means that you've violated the compiler's trust. You've told it you can guarantee the object is of a particular type, and it's not.
https://stackoverflow.com/questions/5289393/casting-variables-in-java 

Access Modifier in Java.
As the name suggests access modifiers in Java helps to restrict the scope of a class, constructor , variable , method or data member. There are four types of access modifiers available in java:
1.	Default – No keyword required. When no access modifier is specified for a class , method or data member – It is said to be having the default access modifier by default.
 
2.	Private. The private access modifier is specified using the keyword private. The methods or data members declared as private are accessible only within the class in which they are declared. Any other class of same package will not be able to access these members.

3.	Protected. The protected access modifier is specified using the keyword protected. The methods or data members declared as protected are accessible within same package or sub classes in different package.

4.	Public. The public access modifier is specified using the keyword public. The public access modifier has the widest scope among all other access modifiers. Classes, methods or data members which are declared as public are accessible from every where in the program. There is no restriction on the scope of a public data members.

https://www.geeksforgeeks.org/access-modifiers-java/ 

Lambda expressions in Java.
One issue with anonymous classes is that if the implementation of your anonymous class is very simple, such as an interface that contains only one method, then the syntax of anonymous classes may seem unwieldy and unclear. In these cases, you're usually trying to pass functionality as an argument to another method, such as what action should be taken when someone clicks a button. Lambda expressions enable you to do this, to treat functionality as method argument, or code as data.
The previous section, Anonymous Classes, shows you how to implement a base class without giving it a name. Although this is often more concise than a named class, for classes with only one method, even an anonymous class seems a bit excessive and cumbersome. Lambda expressions let you express instances of single-method classes more compactly.
https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html 
