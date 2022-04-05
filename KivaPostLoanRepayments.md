The KivaPostLoanRepayments class.

# Methods
## `POST`
### Description
Invocable Method for making a to PA2 of loan balance being paid back.
### Modifier & Type
`static void`
### Parameters
`List<InputResource> inputs`
### Returns
`void`
## `formJSON_KivaLoanRepayments`
### Description
Method for forming JSON string for Kiva Loan Draft
### Modifier & Type
`static String`
### Parameters
`List<Id> LoanId` <br>
### Returns
`String KivaLoanRepaymentsJSONresult`
# Inner Classes
## `WrapperRepayments`
### Description
lorem.
## `WrapperLoanRepayments`
### Description
lorem.
## `InputResource`
### Description
An inner class that allows the `POST` Method to be Invocable while having multiple parameters.
### Invocable Variables
`RepayingKivaLoans` List of Kiva Loan IDs <br>
`CountryLabel` String