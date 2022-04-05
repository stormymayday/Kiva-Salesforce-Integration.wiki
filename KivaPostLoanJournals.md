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
`Kiva_Loan__c ThisKivaLoan` <br>
`List<Kiva_Loan_Participation__c> KLPin` <br>
`List<Kiva_Transaction__c> KTin`
### Returns
`String KivaJournalsJSONresult`
# Inner Classes
## `WrapperJournals`
### Description
lorem.
## `WrapperClientJournals`
### Description
lorem.
## `InputResource`
### Description
lorem. Invocable Variables JournalsForPosting & CountryLabel.