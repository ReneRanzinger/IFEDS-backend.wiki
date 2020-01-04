# Error-handling

1. Let’s define a class '__edu.uga.ccrc.exception.ErrorDetails__' for representing API errors and it holds relevant information about errors that happen during REST calls.

2. Next we use annotations available in SpringBoot to handle error. 
	- RestController annotation represents classes that handle REST operations.
	- ExceptionHandler provides a mechanism to treat exceptions that are thrown during execution of 
          handlers/controllers. This annotation, if used on methods of controller classes, will serve as the entry point 
          for handling exceptions thrown within this controller only. The most common way is to use @ExceptionHandler on 
          methods of @ControllerAdvice classes so that the exception handling will be applied globally or to a subset of 
          controllers.
	- ControllerAdvice annotation enables a single ExceptionHandler to be applied to multiple controllers. This way we 
          can in just one place define how to treat such an exception and this handler will be called when the exception 
          is thrown from classes that are covered by this ControllerAdvice

      So by using @ExceptionHandler and @ControllerAdvice, we’ll be able to define a central point for treating 
      exceptions and wrapping them up in an ErrorDetails object.

3. Now we create a class to handle exceptions.Let's define a class '_edu.uga.ccrc.controller.RestExceptionHandler_' and it extends SpringBoot's ResponseEntityExceptionHandler.ResponseEntityExceptionHandler provides basic handling of SpringMVCExceptions and we will add handlers for new exceptions.This class is annotated with @ControllerAdvice and all the methods in it are annotated with @ExceptionHandler. Each of the mathods handle an exception which could be default or custom exceptions.

4. Now if we want to handle custom exceptions, we create a corresponding custom exception class with constructor under _'edu.uga.ccrc.exception'_ package. We annotate the class with @ResponseStatus indicating the repsonse code it returns. Next we create a corresponding handle method for the custom exception in the '_edu.uga.ccrc.controller.RestExceptionHandler_' class passing the class object of the custom exception to it.
