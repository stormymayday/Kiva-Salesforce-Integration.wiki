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
A wrapper class that converts a list of Kiva Loan Repayments objects into JSON.
### Attributes
`user_id` String <br>
`List<WrapperLoanRepayments> repayments` <br>
## `WrapperLoanRepayments`
### Description
A wrapper class that converts a Kiva Loan Repayment object into JSON.
### Attributes
`amount` Decimal <br>
`loan_id` String <br>
## `InputResource`
### Description
An inner class that allows the `POST` Method to be Invocable while having multiple parameters. <br>
This is achieved by storing the parameters in the `Invocable Variables` of the `InputResource` class, an instance of which is used as a parameter of the `POST` method.
### Invocable Variables
`RepayingKivaLoans` List of Kiva Loan IDs <br>
`CountryLabel` String