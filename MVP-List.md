## Minimum Viable Product features

* Logistics and Admins need to be able to view placed orders according to the dates deliveries are shipped and the following attributes: 
  1. Shipment date
  2. Invoice number (? might not be necessary)
  3. Route number 
  4. Customer ID
  5. Customer
  6. Amount owed
  7. Extra (?)
  8. Whether owed amount has been paid in full (boolean)
  9. Amount received
  10. Amount Credit (? might not be necessary)
  11. Amount received in the form of check/cash
  12. Logistics member's initials
  13. Remaining balance/difference (should be reflected automatically)
  14. Reason code
    * list of possible reasons why full amount is not paid 
  15. Reason aka: notes
    * more detailed description of reason
* Logistics and Admin team members have to be able to edit numbers 8-15, more specifically:
  * Logistics only need to be able to edit 9, 11 and 12
  * Admins should have access to all the fields
* Users should always have the ability to view accounts with outstanding balances
* Accounts that are fully paid should no longer be visible by default