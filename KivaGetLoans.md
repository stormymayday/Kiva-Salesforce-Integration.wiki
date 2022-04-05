The KivaGetLoans class.

# Methods
## `GET`
### Description
Invocable Method for getting Kiva Loans from PA2.
### Modifier & Type
`static void`
### Parameters
`List<InputResource> inputs`
### Returns
`void`
# Inner Classes
## `InputResource`
### Description
An inner class that allows the `GET` Method to be Invocable while having multiple parameters. <br>
This is achieved by storing the parameters in the `Invocable Variables` of the `InputResource` class, an instance which is used as a parameter of the `GET` method.
### Invocable Variables
`limitValue` String<br>
`offsetValue` String<br>
`statusValue` String<br>
`queryValue` String<br>
`CountryLabel` String