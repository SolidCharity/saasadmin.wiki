classes:

* User

* Administrator (is a User)

* Customer (is a User)
  * newsletter: Boolean
  * newsletterSubscribedOn: DateTime
  * newsletterCancelled: DateTime
  * languageCode: DEU, ENG
  * verified: Boolean
  * verificationToken
  * verificationUntil: DateTime
  * OrganisationName
  * PersonName
  * Street_and_Number
  * PostCode
  * City
  * CountryCode
  * EmailAddress
  * IsActive: Boolean

* Instance
  * Id
  * hostname
  * instanceID
  * status: free, reserved, assigned
  * initPasswd
  * lastInteraction: DateTime
  * reservedUntil: DateTime

* Plan
  * Id
  * name: free, basic, pro
  * periodLengthInMonths: Integer
  * currencyCode: EUR, USD
  * costPerPeriod: Decimal
  * noticePeriodTypeInDays: Integer
  * uniqueKey: Name, CurrencyCode, PeriodLengthInMonths

* Contract (linking Customer, Plan and Instance)
  * Id
  * planID: link to Plan
  * customerID: link to Customer
  * instanceID: link to Instance
  * startDate: DateTime
  * endDate: DateTime, can be empty
  * autoRenew: Boolean

* DetailsOfPayment (linked to Contract)
  * ContractID: link to Contract

* DetailsOfPaymentSEPA (is DetailsOfPayment)
  * IBAN
  * Account Owner
  * SEPA Mandate Id