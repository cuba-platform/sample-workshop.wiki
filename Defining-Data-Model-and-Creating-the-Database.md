According to the ER diagram, we will create 4 entities: _**Client**_, _**Mechanic**_, _**SparePart**_ and _**Order**_ and one enumeration _**OrderStatus**_.

 ![Data model](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/5_DATA_MODEL.png)

## 3.1 Client Entity

1. Open the **DATA MODEL** section of the left-hand side navigation panel and click **New** -> **Entity**

2. Set **Class name**: _**Client**_

3. Click **OK**

 ![Create Client entity](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/6_CREATING_DATA_MODEL.png)

4. Click the **New** button under the **Attributes** table

5. Enter **Name**: _**name**_

6. Select the **Mandatory** checkbox

7. Click **Add**

 ![Create name attribute](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/7_CREATING_DATA_MODEL.png)

8. Repeat steps 4-7 to create _**phoneNumber**_ as a **mandatory string** attribute with the **length of 20** and flagged as **unique**

9. Repeat steps 4-7 to create _**email**_ as a **mandatory string** attribute with the **length of 50** and flagged as **unique**

10. Go to the **INSTANCE NAME** tab of the entity designer screen. On this tab you can specify the default string representation of an entity to be shown in tables, dropdowns, etc.

11. Select _**name**_ and _**phoneNumber**_ fields one by one

 ![Client instance name](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/8_CREATING_DATA_MODEL.png)

12. Clicking the SOURCE and DDL PREVIEW tabs you can find your Entity bean implementation annotated with the `javax.persistence` annotations and SQL script for creating the corresponding table

13. Click **OK** in the right-top corner of the entity designer screen to save the entity

## 3.2 Mechanic Entity

1. Create a **New entity** with **Class name**: _**Mechanic**_ and click OK

2. Click the New button under the Attributes table. 

 `Mechanic` will be a system user, let’s add the user attribute with a link to the User entity. The User entity is a standard entity storing system users in the CUBA Platform.

3. Fill up the **Create attribute** form as following and click OK

 *  **Name: _user_**
 *  **Attribute type: _Association_**
 *  **Type: _User [sec$User]_**
 *  **Cardinality: _MANY_TO_ONE_**
 *  **Mandatory: _Yes_**

 ![Create user attribute](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/9_CREATING_DATA_MODEL.png)

 Studio has generated the name of the association column in the DB automatically. 

4. Create one more attribute. For mechanics we’ll need one more mandatory attribute **Hourly Rate**. 
 
 Apply the following settings and click **Add**:
 *  **Name: _hourlyRate_**
 *  **Type: _BigDecimal_**
 *  **Mandatory: _Yes_**

5. Move to the **INSTANCE NAME** tab and select _**user**_ as an instance name for Mechanic

6. Check that your _Mechanic_ entity corresponds to the picture below and click **OK**

 ![Mechanic entity](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/10_CREATING_DATA_MODEL.png)

## 3.3 SparePart Entity

1. Create a **New entity** with **Class name**: _**SparePart**_

2. Add an attribute

 *  **Name: _title_**
 *  **Type: _String_**
 *  **Mandatory: _Yes_**
 *  **Unique: _Yes_**

3. Add an attribute

 *  **Name: _description_**
 *  **Type: _String_**
 *  **Length: _Unlimited_**

4. Add an attribute

 *  **Name: _price_**
 *  **Type: _BigDecimal_**
 *  **Mandatory: _Yes_**

5. Go to the INSTANCE NAME tab and select the **title** attribute as the entity instance name

6. Check that that your SparePart entity corresponds to the picture below and click **OK**

 ![SparePart entity](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/11_CREATING_DATA_MODEL.png)

## 3.4 OrderStatus Enum

For the Order entity, we’ll need to create the OrderStatus enum first. The status will be stored in the DB as numeric values. 

1. Open the **DATA MODEL** section of the left-hand side navigation panel and click **New -> Enumeration**. 

2. Enter **Class name**: _**OrderStatus**_

3. Add values in the uppercase according to the Java naming convention:
 *  **NEW 10**
 *  **IN_PROGRESS 20**
 *  **READY 30**

4. Check that your **_OrderStatus_** enum corresponds to the picture below and click **OK**. Similar to entities, we can check the generated Java code in the Source tab.

 ![OrderStatus enum](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/12_CREATING_DATA_MODEL.png)

## 3.5 Order Entity

The last missing entity of our data model is Order.

1. Create a **New entity** with **Class name**: _**Order**_

2. To add a link to the client, add an attribute which is a relation to the Client entity. 

 *  **Name: _client_**
 *  **Attribute type: _ASSOCIATION_**
 *  **Type: _Client_**
 *  **Cardinality: _MANY_TO_ONE_**
 *  **Mandatory: _Yes_**

3. Then add a link to the mechanic that performs the order. Add an attribute:

 * **Name: _mechanic_**
 * **Attribute type: _ASSOCIATION_**
 * **Type: _Mechanic_**
 * **Cardinality: _MANY_TO_ONE_**
 * **Mandatory: _Yes_**

4. Add the order description, this will be an unlimited length string:

 *  **Name: _description_**
 *  **Type: _String_**
 *  **Length: _Unlimited_**

5. Similarly, add the hoursSpent attribute:

 *  **Name: _hoursSpent_**
 *  **Type: _Integer_**

6. And the amount attribute

 * **Name: _amount_**
 * **Type: _BigDecimal_**

7. Now we need to link our order with the SparePart list. Add an attribute

 *  **Name: _parts_**
 *  **Attribute type: _ASSOCIATION_**
 *  **Type: _SparePart_**
 *  **Cardinality: _MANY_TO_MANY_**

 The Studio will offer to create an inverse attribute - click **No**

8. The last attribute will be status. Add the attribute, in the creation dialogue, specify the ENUM type and set mandatory.

 *  **Name: _status_**
 *  **Attribute type: _Enum_**
 *  **Type: _OrderStatus_**

9. Set the **INSTANCE NAME** for the _**Order**_ entity to its **description** attribute

10. Check that that your Order entity corresponds to the picture below and click **OK**

 ![Order entity](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/13_CREATING_DATA_MODEL.png)

## 3.6 Generate DB Scripts and Create the Database

1. Click the **Generate DB scripts** at the bottom of the **DATA MODEL** section; the CUBA Studio will generate a script to create tables and constraints

2. Click **Save and close** and the Studio will save the scripts into a special directory of our project, so we will be able to access them if needed

 ![DB scripts](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/14_CREATING_DATA_MODEL.png)

3. Invoke the **Run — Create database** action from the menu to create a database

 ![Run - Create database](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/15_CREATING_DATA_MODEL.png)

4. The CUBA Studio warns us that the old DB will be deleted, click **OK**

[next →](Auto-generated-CRUD-UI)