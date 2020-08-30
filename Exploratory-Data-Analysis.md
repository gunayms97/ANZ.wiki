Welcome to the ANZ wiki!

 Loading data

`anz <- read.csv("anz.csv", na.strings = c("NA",""))`
 
`dim(anz)` #Data have 12043 rows and 23 columns

[1] 12043    23

`library(tidyverse)`

`glimpse(anz)`

Rows: 12,043
Columns: 23
$ status            <chr> "authorized", "authorized", "authorized", "...

$ card_present_flag <int> 1, 0, 1, 1, 1, NA, 1, 1, 1, NA, NA, NA, 1, ...

$ bpay_biller_code  <chr> NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA,...

$ account           <chr> "ACC-1598451071", "ACC-1598451071", "ACC-12...

$ currency          <chr> "AUD", "AUD", "AUD", "AUD", "AUD", "AUD", "...

$ long_lat          <chr> "153.41 -27.95", "153.41 -27.95", "151.23 -...

$ txn_description   <chr> "POS", "SALES-POS", "POS", "SALES-POS", "SA...

$ merchant_id       <chr> "81c48296-73be-44a7-befa-d053f48ce7cd", "83...

$ merchant_code     <int> NA, NA, NA, NA, NA, NA, NA, NA, NA, NA, NA,...

$ first_name        <chr> "Diana", "Diana", "Michael", "Rhonda", "Dia...

$ balance           <dbl> 35.39, 21.20, 5.71, 2117.22, 17.95, 1705.43...

$ date              <chr> "8/1/2018", "8/1/2018", "8/1/2018", "8/1/20...

$ gender            <chr> "F", "F", "M", "F", "F", "M", "F", "F", "F"...

$ age               <int> 26, 26, 38, 40, 26, 20, 43, 43, 27, 40, 19,...

$ merchant_suburb   <chr> "Ashmore", "Sydney", "Sydney", "Buderim", "...

$ merchant_state    <chr> "QLD", "NSW", "NSW", "QLD", "QLD", NA, "VIC...

$ extraction        <chr> "2018-08-01T01:01:15.000+0000", "2018-08-01...

$ amount            <dbl> 16.25, 14.19, 6.42, 40.90, 3.25, 163.00, 61...

$ transaction_id    <chr> "a623070bfead4541a6b0fff8a09e706c", "13270a...

$ country           <chr> "Australia", "Australia", "Australia", "Aus...

$ customer_id       <chr> "CUS-2487424745", "CUS-2487424745", "CUS-21...

$ merchant_long_lat <chr> "153.38 -27.99", "151.21 -33.87", "151.21 -...

$ movement          <chr> "debit", "debit", "debit", "debit", "debit"...



`colnames(anz)` #Names of the columns

 [1] "status"            "card_present_flag" "bpay_biller_code" 
 [4] "account"           "currency"          "long_lat"         
 [7] "txn_description"   "merchant_id"       "merchant_code"    
[10] "first_name"        "balance"           "date"             
[13] "gender"            "age"               "merchant_suburb"  
[16] "merchant_state"    "extraction"        "amount"           
[19] "transaction_id"    "country"           "customer_id"      
[22] "merchant_long_lat" "movement"   

#Columns with missing values

`colSums(is.na(anz))`

           status card_present_flag  bpay_biller_code           account 
                0              4326             11158                 0 
         currency          long_lat   txn_description       merchant_id 
                0                 0                 0              4326 
    merchant_code        first_name           balance              date 
            11160                 0                 0                 0 
           gender               age   merchant_suburb    merchant_state 
                0                 0              4326              4326 
       extraction            amount    transaction_id           country 
                0                 0                 0                 0 
      customer_id merchant_long_lat          movement 
                0              4326                 0 


 #delete columns with 92% NA's

 `anz <- anz[,-c(3,9)]`

library(Amelia)

`missmap(anz, col = c("black","grey"))`






