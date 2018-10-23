# Database Schema

## Users

note: user authentication will be handled by Devise.

Project request was to not require individual account admins and logistics members to have their own login credentials rather these accounts will be shared by departments.


### System Admin
note: TBD if individual accounts should be implemented, will assume it is not necessary for the time being.

| Column Name | Data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| username | string | "Admin" |
| timestamps | date |  |


### Accounts Admin

| Column Name | Data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| username | string | "Accounts" |
| timestamps | date |  |

### Logistics

| Column Name | Data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| username | string | "Logistics" |
| timestamps | date |  |

### Accounts

| Column Name | Data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| shipment_date | integer | required |
| invoice_number | integer | NC* |
| route_number | integer | required |
| customer_id | integer | required |
| customer | string | required |
| amount_owed | integer | required |
| extra | NC* | NC* |
| received | boolean | required, default: false |
| amount_credit | integer | NC*|
| received_in_check_or_cash | integer |  |
| logistics_checker | string | required if certain fields have values |
| reason_code | string | validates value's inclusion in given list* |
| reason_detail | string |  |
| timestamps | date |  |


NC* - need clarification <br/>
list* - will update with list of reason codes when received
