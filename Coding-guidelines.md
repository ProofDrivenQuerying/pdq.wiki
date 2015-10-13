This page gather coding guideline we should agree on when PDQ for the project. During code reviews, the reviewer should ensure these guidelines are respected. 

# Code-level documentation

Every package, class, method and attributes, must have up-to-date and concise documentation.

Javadoc blocks come directly before the items being documented, and may feature '@'-prefixed annotations, used for prettier HTML formatting. 

	/**
	 * Description of SomeInterface
	 * @author Author Name
	 */
	public interface SomeInterface {
	}


For packages, this requires an additional specific file called package-info.java, stored in the package it self and containing the package name, preceded with a typical javadoc block.

	/**
	 * Here comes the description of the package
	 *
	 * @author Author Name
	 */
	package uk.ac.ox.cs.pdq.planner.parallel;

# Code formatting
To ease code comparison, it is good to all use the same code formatting conventions.
What is used currently is the "Java Conventions", which comes as a built-in style in Eclipse.
If it is not set so, you can do it from the Preferences menu: `Java>Code Style>Formatter`

To format the code according to the style automatically (e.g. before a commit), right-click on the project, then `Source > Format`.

# Obsolete and unused code

Code that is not used should be kept in the repository only if:

its purpose is clear, its fit in the architecture, its documentation and tests are being maintained,

Other code should be deleted. It can be restored via version control.

This also applies to tests.

# Preconditions vs. assertions
There are currently two concurrent ways consistency is check in the code.

## Java's Assertions
Assertions are Java's own mechanism for checking consistency. They take the following form:
    assert boolean-condition;
    assert boolean-condition : "Optional error message";

At runtime, when the condition is not met, an `AssertionError` is thrown.

The use of assertions have both pros and cons:
 - Pros: they can be turned-off at compilation time to improve performances
 - Cons: they throw Errors rather than Exceptions, which cannot be caught without compromising the consistency of the JVM.

## Guava's Precondition
These are static method to they allow to check certain properties are any given time, and throw a RuntimeException is the conditions are not met.
For instance:
 * `Preconditions.checkNotNull(bla)`: throws a NullPointerException if bla is null
 * `Preconditions.checkArgument(arg >= 0)`: throws an IllegalArgumenException is arg is negative.
 * `Preconditions.checkState(arg >= 0)`: throws an IllegalStateException is arg is negative.

Unlike assertions, preconditions cannot be "turned off". As pointed by George, in the libraries own documentation:
> The goal of this class is to improve readability of code, but in some circumstances this may come at a significant performance cost. Remember that parameter values for message construction must all be computed eagerly, and autoboxing and varargs array creation may happen as well, even when the precondition check then succeeds (as it should almost always do in production). In some circumstances these wasted CPU cycles and allocations can add up to a real problem. Performance-sensitive precondition checks can always be converted to the customary form:

> if (value < 0.0) {
> throw new IllegalArgumentException("negative value: " + value);
> }}

### Choosing the right preconditions
There are cases where one wants to ensure an argument is not null. For this, there are two options:
 * `Preconditions.checkNotNull(arg)`
 * `Preconditions.checkArgument(arg != null)`.
This is not a huge things, but it can create problems in UTs. I recommend the latter, which I find more informative (when this is thrown, we known right away, i.e. from the StackTrace, there is something wrong with the way the method is called). I prefer to reserve the former to check for null pointer inside the body of a method, for instance in a loop.

*Bottom line:* we should use assertions preferentially in CPU/IO intensive code to factor them out more easily in experiments (e.g. in the chase, explorers, runtime iterators), and reserve the guava-style preconditions for non-intensive, interactive, and user-facing code.
