# Class Diagram
![class diagram](https://github.com/KavachNetworks/Vinayak-Jaiwant-Retail-Store-Management/blob/master/img/class.jpg?raw=true)
In the class diagram, we have the following classes :
* Goods
* Supplier
* Retailer
* Customer

In the Goods class,
We have the following attributes :
* goodsId (Id for the goods)
* goodsName (Name for the goods)
* goodsQuantity (Quantity of the goods)
* goodsPrice (Cost of the goods)

We have the following instances : 
* addGoods() (to add goods)
* removeGoods() (to remove goods)
* orderGoods() (to order goods)
* updateGoods() (to update goods)

The above instances can be used to transact with the Retailer class.

In the Supplier Class,
We have the following attributes :
* supplierId 
* supplierName
* supplierAddress
* quantityOrder
* orderId
* amount 

The above attributes can be updated to the Goods attributes directly.

We have the following instances : 
* addSupplier()
* removeSupplier()
* updateSupplier()

In the Retailer class,
We have the following attributes : 
* retailerName
* retailerAddress

We have the following Instances : 
* viewGoods() 
* viewCustomer() 
* viewSupplier()

The above instances can be used to transact with the retailer class and also can be used with Customer's attributes.

In the Customer class,
We have the following attributes : 
* customerId
* customerName 
* customerAddress 
* paymentMode 

The above attributes can be used by the Goods class.

We have the following Instances : 
* addCustomer()
* removeCustomer()
* updateCustomer()

