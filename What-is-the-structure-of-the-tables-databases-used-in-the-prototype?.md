Kang et al. briefly describe the tables that are used in their test bed. Here is a translation to mySQL. These tables were obviously converted to C structs in order to be used with Berkeley DB.


````CREATE DATABASE stock_trading;````

````CREATE TABLE Stocks(````
       ````stock_symbol     VARCHAR(10), ````
       ````full_name        VARCHAR(128));````

````CREATE TABLE Quotes(````
       ````symbol                   VARCHAR(10),````
       ````current_price            DECIMAL(5,2),````
       ````trade_time               DATETIME,````
       ````low_price_day            DECIMAL(5,2),````
       ````high_price_day           DECIMAL(5,2),````
       ````perc_price_change        DECIMAL(5,2),````
       ````bidding_price            DECIMAL(5,2),````
       ````asking_price             DECIMAL(5,2),````
       ````trade_volume             INTEGER,````
       ````market_cap               DECIMAL(5,2));````

````CREATE TABLE Quotes_Hist(````
       ````symbol                   VARCHAR(10),````
       ````current_price            DECIMAL(5,2),````
       ````trade_time               DATETIME,````
       ````low_price_day            DECIMAL(5,2),````
       ````high_price_day           DECIMAL(5,2),````
       ````perc_price_change        DECIMAL(5,2),````
       ````bidding_price            DECIMAL(5,2),````
       ````asking_price             DECIMAL(5,2),````
       ````trade_volume             INTEGER,````
       ````market_cap               DECIMAL(5,2));````

````CREATE TABLE Portfolios(````
       ````portfolio_id             VARCHAR(10),````
       ````account_id               VARCHAR(10),````
       ````symbol                   VARCHAR(10),````
       ````hold_stocks              INTEGER,````
       ````to_sell                  TINYINT,````
       ````number_sell              INTEGER,````
       ````price_sell               DECIMAL(5,2),````
       ````to_buy                   TINYINT,````
       ````number_buy               INTEGER,````
       ````price_buy                DECIMAL(5,2));````

````CREATE TABLE Accounts(````
       ````account_id               VARCHAR(10),````
       ````user_name                VARCHAR(128),````
       ````password                 VARCHAR(32));````

````CREATE TABLE Currencies(````
       ````currency_symbol          VARCHAR(3),````
       ````exchange_rate_usd        DECIMAL(5,2),````
       ````country                  VARCHAR(200),````
       ````currency_name            VARCHAR(100));````

````CREATE TABLE Personal(````
       ````account_id               VARCHAR(10),````
       ````last_name                VARCHAR(128),````
       ````first_name               VARCHAR(128),````
       ````address                  VARCHAR(128),````
       ````address_2                VARCHAR(128),````
       ````city                     VARCHAR(32),````
       ````state                    VARCHAR(10),````
       ````country                  VARCHAR(10),````
       ````phone                    VARCHAR(16),````
       ````email                    VARCHAR(128));````

````SHOW TABLES;````