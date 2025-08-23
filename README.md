# Roboshop-Shipping-Module

Login with Your USER  ===> Browser the Products ===> Try to Add the Product to your CART

When USER Checkout it show the List of Countries, based on user selected Country it will show the COST Details  

For that We need "SHIPING" Module

```
OUR Goal ===> USER Checkout it show the List of Countries, based on user selected Country it will show the COST Details
```
<img width="951" height="394" alt="image" src="https://github.com/user-attachments/assets/295bae8a-2184-4f9a-95b3-352835e0ce76" />
<img width="941" height="422" alt="image" src="https://github.com/user-attachments/assets/f448d71d-b20d-46f5-b257-fc5ad28943bc" />



# Project Flow
<img width="1029" height="710" alt="image" src="https://github.com/user-attachments/assets/e9af9ad6-16ef-4752-8017-c1ad4d7d4d29" />


# What we need to do to Achieve these

### Setp:1 => setup DB-Tier 
Setup "MYSQL DB" which stores  stores "Countries & Regions" Information -> Refer "MYSQL.md"


### Setp:2 => setup App-Tier 
Setup "SHIPPING Module" which which Fetch  the "Countries & Regions" DATA From DB and gave the Final Amount based on country selection -> Refer "Shipping.md"

### Setp:3 => setup Web-Tier 
Setup "Frontend" which Redirect Traffic from Frontend to SHIPPING Server to get the Details -> Refer "frontend.md"

