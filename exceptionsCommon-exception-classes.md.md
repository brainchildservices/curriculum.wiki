## Slide 1

# Using Standard Exception Types

This section describes the standard exceptions provided by the Framework and the details of their usage. The list is by no means exhaustive. Please refer to the .NET Framework reference documentation for usage of other Framework exception types.

## Exception and SystemException

❌ DO NOT throw [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=net-5.0) or [System.SystemException](https://docs.microsoft.com/en-us/dotnet/api/system.systemexception?view=net-5.0).

❌ DO NOT catch `System.Exception` or `System.SystemException` in framework code, unless you intend to rethrow.

❌ AVOID catching `System.Exception` or `System.SystemException`, except in top-level exception handlers.

## Slide 2

## ApplicationException

❌ DO NOT throw or derive from [ApplicationException](https://docs.microsoft.com/en-us/dotnet/api/system.applicationexception?view=net-5.0).

## InvalidOperationException

✔️ DO throw an InvalidOperationException if the object is in an inappropriate state.

## ArgumentException, ArgumentNullException, and ArgumentOutOfRangeException

✔️ DO throw [ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception?view=net-5.0) or one of its subtypes if bad arguments are passed to a member. Prefer the most derived exception type, if applicable.

✔️ DO set the `ParamName` property when throwing one of the subclasses of `ArgumentException`.

This property represents the name of the parameter that caused the exception to be thrown. Note that the property can be set using one of the constructor overloads.

✔️ DO use `value` for the name of the implicit value parameter of property setters.

## Slide 3

## NullReferenceException, IndexOutOfRangeException, and AccessViolationException

❌ DO NOT allow publicly callable APIs to explicitly or implicitly throw NullReferenceException, AccessViolationException, or IndexOutOfRangeException. These exceptions are reserved and thrown by the execution engine and in most cases indicate a bug.

Do argument checking to avoid throwing these exceptions. Throwing these exceptions exposes implementation details of your method that might change over time.

## StackOverflowException

❌ DO NOT explicitly throw [StackOverflowException](https://docs.microsoft.com/en-us/dotnet/api/system.stackoverflowexception?view=net-5.0). The exception should be explicitly thrown only by the CLR.

❌ DO NOT catch `StackOverflowException`.

It is almost impossible to write managed code that remains consistent in the presence of arbitrary stack overflows. The unmanaged parts of the CLR remain consistent by using probes to move stack overflows to well-defined places rather than by backing out from arbitrary stack overflows.

## Slide 4

## OutOfMemoryException

❌ DO NOT explicitly throw [OutOfMemoryException](https://docs.microsoft.com/en-us/dotnet/api/system.outofmemoryexception?view=net-5.0). This exception is to be thrown only by the CLR infrastructure.

## ComException, SEHException, and ExecutionEngineException

❌ DO NOT explicitly throw [COMException](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.comexception?view=net-5.0), [ExecutionEngineException](https://docs.microsoft.com/en-us/dotnet/api/system.executionengineexception?view=net-5.0), and [SEHException](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.sehexception?view=net-5.0). These exceptions are to be thrown only by the CLR infrastructure.

_Portions © 2005, 2009 Microsoft Corporation. All rights reserved._

_Reprinted by permission of Pearson Education, Inc. from Framework Design Guidelines: Conventions, Idioms, and Patterns for Reusable .NET Libraries, 2nd Edition by Krzysztof Cwalina and Brad Abrams, published Oct 22, 2008 by Addison-Wesley Professional as part of the Microsoft Windows Development Series._


Ref:- https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/using-standard-exception-types