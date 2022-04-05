The KivaPostLoanJournals class.

# Methods
## `POST`
### Description
Invocable Method that takes in a list of all journals ready to be posted and sends them to PA2 with one call.
### Modifier & Type
`static void`
### Parameters
`List<InputResource> inputs`
### Returns
`void`
## `formJSON_KivaJournals`
### Description
Method for forming JSON string for Kiva Loan Journals
### Modifier & Type
`static String`
### Parameters
`List<Id> JournalIds` <br>
### Returns
`String KivaJournalsJSONresult`
# Inner Classes
## `WrapperJournals`
### Description
A wrapper class that converts a list of Kiva Journal objects into JSON.
### Attributes
`List<WrapperClientJournals> clientJournals` <br>
## `WrapperClientJournals`
### Description
A wrapper class that converts Kiva Journal object into JSON.
### Attributes
`body` String <br>
`image_url` String <br>
`internal_client_id` String <br>
`internal_loan_id` String <br>
`subject` String <br>
## `InputResource`
### Description
An inner class that allows the `POST` Method to be Invocable while having multiple parameters. <br>
This is achieved by storing the parameters in the `Invocable Variables` of the `InputResource` class, an instance of which is used as a parameter of the `POST` method.
### Invocable Variables
`JournalsForPosting` List of Kiva Journal IDs <br>
`CountryLabel` String