Checked exceptions are a good idea but [not so good in practice](https://kotlinlang.org/docs/reference/exceptions.html#checked-exceptions). Historically, we have a lot of checked exceptions in Lyo. What we would like to do is to move away from the meaningless checked exceptions towards:

* [Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html) whenever there is a result or not
* Unchecked exception if the issue is not occurring normally
* Unambiguous and scope-limited checked exceptions were multiple flows can occur (e.g. a GET can always get a 404 or 401).

## Optional

I find the following pattern useful when the result is too hard to check with exceptions: a `Res` class is always returned with a `value` field that is `Optional`. If it's empty, the client goes into the rest of the result and check various params (for us, could be HTTP code or the SHACL report &c). 

## Unchecked exceptions

Exceptions that shall always be wrapped in an unchecked exception:

* DatatypeConfigurationException
* IllegalAccessException,
* IllegalArgumentException,
* InstantiationException,
* InvocationTargetException,
* URISyntaxException,
* SecurityException,
* NoSuchMethodException

Some of these exceptions are RuntimeExceptions and should have never been declared as checked on the methods before.

Other exceptions that shall not be checked:

* bad config (you just get this exception in your debugger / test harness and make sure to fix the config)
* extremely rare occurrences (when was the last time your log file write to an SSD failed with an `IOException`?!)

## Checked exceptions

If you want to throw a checked exception, make sure a potential receiver can recover from it in an unambiguous way. A good example of it is in the Lyo Client, where `JazzAuthErrorException` indicates wrong credentials and `JazzAuthFailedException` is used for other 4xx user errors related to OAuth.

Always check existing [core](https://github.com/eclipse/lyo.core/tree/master/org.eclipse.lyo.oslc4j.core/src/main/java/org/eclipse/lyo/oslc4j/core/exception) and [client](https://github.com/eclipse/lyo.client/tree/master/org.eclipse.lyo.client.java/src/main/java/org/eclipse/lyo/client/exception) before defining a new exception.

Make sure a new exception has a ctor so that you can wrap another exception when throwing it!