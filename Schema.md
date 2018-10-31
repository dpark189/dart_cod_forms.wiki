# Database Schema

## Users

note: user authentication will be handled by Devise so not all the details will be reflected here for user tables.

Project request was to not require individual account admins and logistics members to have their own login credentials rather these accounts will be shared by departments.


### System Admin
note: TBD if individual accounts should be implemented, will assume it is not necessary for the time being.

| Column Name | Data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| username | string | required, unique |
| encrypted_password | string |   |
| reset_password_token | string |   |
| reset_password_sent_at | datetime |   |
| remember_created_at | datetime |   |
| created_at | datetime |   |
| updated_at | datetime |   |
| role | string | required, included in [logistics, accounting] |

### Accounts

| Column Name | Data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key |
| ship_date | integer | required |
| invoice_number | integer | NC* |
| route_number | integer | required |
| customer_id | integer | required |
| customer | string | required |
| amount_owed | integer | required |
| extra | NC* | NC* |
| amount_received | boolean | required, default: false |
| amount_credit | integer | NC*|
| received_as_check_or_cash | integer |  |
| logistics_agent_initials | string | required if certain fields have values |
| reason_code | string | validates value's inclusion in given list* |
| reason_detail | string |   |
| credit | integer |  |
| accounting_completed| boolean |   |
| location | string |   |
| logistics_completed | boolean |   |
| logistics_completed_date | datetime |   |
| accounting_completed_date | datetime |   |
| created_at | datetime |   |
| updated_at | datetime |   |


NC* - need clarification <br/>
list* - will update with list of reason codes when received
