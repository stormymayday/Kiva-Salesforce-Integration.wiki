The KivaPostLoanDraft class.

# Methods
## `POST`
### Description
Invocable Method for making a callout to PA2 on selected Kiva Loan Drafts.
### Modifier & Type
`static void`
### Parameters
`List<InputResource> inputs`
### Returns
`void`
## `formJSON_KivaLoanDraft`
### Description
Method for forming JSON string for Kiva Loan Draft
### Modifier & Type
`static String`
### Parameters
`Kiva_Loan__c ThisKivaLoan` <br>
`List<Kiva_Loan_Participation__c> KLPin` <br>
`List<Kiva_Transaction__c> KTin`
### Returns
`String KivaJSONresult`
# Inner Classes
## `WrapperKivaLoan`
### Description
A wrapper class that converts the.
Includes WrapperKivaLoanParticipation & 
## `WrapperKivaLoanParticipation`
### Description
A wrapper class that.
## `WrapperKivaTransactions`
### Description
A wrapper class that.
## `InputResource`
### Description
An inner class that allows the `POST` Method to be Invocable while having multiple parameters.
### Invocable Variables
`KivaLoanDrafts` List of Kiva Loan IDs <br>
`CountryLabel` String