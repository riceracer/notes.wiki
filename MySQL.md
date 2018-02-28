# Log in to DB

    mysql <db_name> -u <user_name> -p

# Show all tables

    show tables;

# describe table

    desc <table_name>;

# show create table SQL

    show create table <table_name>;

# Group by date of a datetime field

    select date(date_field), count(1) from my_table group by date(date_field);



