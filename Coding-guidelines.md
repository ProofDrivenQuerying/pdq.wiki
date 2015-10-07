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

# Obselete and unused code

Code that is not used should be kept in the repository only if:

its purpose is clear, its fit in the architecture, its documentation and tests are being maintained,

Other code should be deleted. It can be restored via version control.

This also applies to tests.

