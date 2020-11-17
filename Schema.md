Skip to content
Search or jump to…

Pull requests
Issues
Marketplace
Explore
 
@jaelapen0 
Learn Git and GitHub without any code!
Using the Hello World guide, you’ll start a branch, write comments, and open a pull request.


jaelapen0
/
batmanhood
1
0
0
Code
Issues
4
Pull requests
Actions
Projects
Wiki
Security
Insights
Settings
Editing Schema
Schema
    
Edit mode: 
Markdown
# users
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| email | string | not null, indexed, unique|
| first_name | string | not null|
| last_name | string| not null|
| buying_power| decimal| not null|
|session_token| string | not null, indexed , unique|
|password_digest| string| not null|
|created_at | datetime| not null|
|updated_at | datetime |not null|

# stocks
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| stock_name | string | not null|
| ticker_symbol | string | not null|
|created_at | datetime| not null|
|updated_at | datetime |not null|

# watchlist
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| `user_id` | integer | not null, foreign_key|
| `ticker_symbol` | string | not null, foreign_key, indexed, unique|
|created_at | datetime | not null|
|updated_at | datetime |not null|

# transactions
| column name| data type | details |
| -----------|-----------|---------|
| id         | integer| not null, primary key|
| `user_id` | integer | not null, foreign_key|
| `ticker_symbol` | string | not null, foreign_key, indexed, unique|
| transaction_type | string | not null|
| shares_quantity | integer | not null|
|price_per_share| decimal| |not null|
| is_completed | boolean| not null, default: false|
|created_at | datetime| not null|
|updated_at | datetime |not null|
Edit message
Write a small message here explaining this change. (Optional)
© 2020 GitHub, Inc.
Terms
Privacy
Security
Status
Help
Contact GitHub
Pricing
API
Training
Blog
About
