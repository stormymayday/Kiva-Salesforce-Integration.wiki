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
A wrapper class that converts Kiva Loan object into JSON which also includes lists of related Kiva Loan Participants and Transactions.
### Attributes
`activity_id` String <br>
`client_waiver_signed` Boolean <br>
`currency_x` String <br>
`description` String <br>
`description_language_id` Integer <br>
`disburse_time` String <br>
`group_name` String <br>
`image_url` String <br>
`internal_client_id` String <br>
`internal_loan_id` String <br>
`loanuse` String <br>
`location` String <br>
`rep_person_id` Decimal <br>
`theme_type_id` Integer <br>
`List<WrapperKivaLoanParticipation> entreps` <br>
`List<WrapperKivaTransactions> schedule` <br>
## `WrapperKivaLoanParticipation`
### Description
A wrapper class that converts Kiva Loan Participantion object into JSON.
### Attributes
`amount` Decimal <br>
`client_id` String <br>
`first_name` String <br>
`gender` String <br>
`last_name` String <br>
`loan_id` String <br>
## `WrapperKivaTransactions`
### Description
A wrapper class that converts Kiva Transaction object into JSON.
### Attributes
`date_x` String <br>
`interest` Decimal <br>
`principal` Decimal <br>
## `InputResource`
### Description
An inner class that allows the `POST` Method to be Invocable while having multiple parameters. <br>
This is achieved by storing the parameters in the `Invocable Variables` of the `InputResource` class, an instance of which in turn is used as a parameter of the `POST` method.
### Invocable Variables
`KivaLoanDrafts` List of Kiva Loan IDs <br>
`CountryLabel` String