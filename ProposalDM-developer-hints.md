The minimum requirement for working with the model code is that Java JDK 11 is installed. If you intend to work with the Eclipse VODSL editor, then it is recommended that exactly the JDK 11 is installed as that is the only version that has been explicitly tested.

To work with the standards document, then it is necessary to have the [ivoatex dependencies](https://github.com/ivoa-std/ivoatex) installed (latex being the main one).

The main strategy is to write unit test for as many use cases of the model as possible to ensure that it will work as widely as possible.

## Continuous integration

The project is using GitHub's continuous integration capabilities to regenerate the [documentation](../releases/download/auto-pdf-preview/ProposalDM-draft.pdf) and run the [tests](../actions/workflows/test.yml) when anything is checked-in to the project.

## Detailed topics
* [[Installing the Eclipse VODSL editor]]
* [[Using the Eclipse VODSL Plugin Features]]
* [[Using Gradle to build from the command line]]
* [[Writing unit tests for the model]]