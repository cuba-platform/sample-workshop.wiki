## 6.1 Integration with IDE and Project Structure

Let’s have a look how our project looks from inside. Keep your application up and running and follow the steps:

 1. Launch IntelliJ IDEA. The IDE should be up and running to enable [integration](https://doc.cuba-platform.com/manual-latest/ide_integration.html) with the CUBA Studio. If you don’t have the CUBA Plugin installed, please install it, cause it is used as a communication bridge between the Studio and IDE

 2. Go to the **Project properties** section in Studio.

 3. Click the **IDE** button. The Studio will generate project files and open the project in the IDE

 ![IDE button in Studio](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/55_DEVELOPMENT_BEYOND_CRUD.png)

 3. Move to the IDE and press **Alt+1** to see the project structure. By default, any project consists of 4 [modules](https://doc.cuba-platform.com/manual-latest/app_modules.html): **global, core, web, gui**.

 * **global** - data model classes
 * **core** - middle tier services
 * **gui** - common component interfaces; screens and components for both Web and Desktop clients and
 * **web** - screens and components for Web client

 ![Project modules](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/56_DEVELOPMENT_BEYOND_CRUD.png)

## 6.2 Customization of Existing Screens and Hot deploy

In this chapter we will polish our Orders browser and editor by adding logic into the controller and changing the user interface.

### 6.2.1 Initialization of a New Record in Editor

 Let’s solve the first problem with an empty status of the newly creating orders. A new order should be created with the NEW order status pre-set.

 1. Go to the **GENERIC UI** section of the navigation panel in the CUBA Studio

 2. Select the **order-edit.xml** screen

 3. Click the **IDE** button on top of the section. Screen descriptor appears in your IDE. You can make any changes right from the source code because The Studio and an IDE has two ways synchronisation 

 4. Hold **Ctrl** button and click on **OrderEdit** in class attribute of the XML descriptor to navigate to its implementation

 ![order-edit.xml](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/57_DEVELOPMENT_BEYOND_CRUD.png)

 5. Override method _**initNewItem**_ and set status _**OrderStatus.NEW**_ to the passed order:
 
  ```java
    public class OrderEdit extends AbstractEditor<Order> {
        @Override
        protected void initNewItem(Order item) {
            super.initNewItem(item);
            item.setStatus(OrderStatus.NEW);
        }
    }
  ```

 6. We haven’t stopped our application and it is still up and running in the browser. Open/Reopen **Application — Orders** screen

 7. Click **Create**
 
 8. We see our changes, although we haven’t restarted the server. The CUBA Studio automatically detects and the hot-deploys changes, except for the data model, which saves a lot of time while UI development and business logic development
 
 ![Order editor](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/58_DEVELOPMENT_BEYOND_CRUD.png)

### 6.2.2 Adding Standard Excel Action to the Orders Browser

The standard screens contain **Create**, **Edit**, and **Remove** [actions](https://doc.cuba-platform.com/manual-latest/gui_Action.html) by default. Let’s add an action to export the order list to Excel, which is also a [standard action](https://doc.cuba-platform.com/manual-latest/list_actions.html) you can use out of the box. You can follow the [link](https://doc.cuba-platform.com/manual-6.2/list_actions.html) to learn more about standard actions.

 1. Open the **order-browse.xml** screen in the Studio

 2. Select table component, go to properties panel

 3. Click the **edit** button in the actions property

 4. **Add** a new action row to the list

 5. Specify id as _excel_ for this action

 6. Click **OK**

 ![Adding Standard Excel Action to the Orders Browser](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/59_DEVELOPMENT_BEYOND_CRUD.png)

 7. Add a new button to the button panel (**drag and drop** it from the components palette into the hierarchy of components)

 8. Select _**ordersTable.excel**_ action for the button using properties panel

 9. Save the screen by clicking **OK** in the top-right corner

 ![Adding Standard Excel Action to the Orders Browser](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/60_DEVELOPMENT_BEYOND_CRUD.png)

 10. Let’s use the magic of hot deploy once again. **Open/Reopen** the Orders screen
 
 11. Click **Excel** to export your orders to an XSL file

### 6.2.3 Adding Custom Behaviour

Our mechanics are yelling that it’s too annoying to go to the Order editor every time they want to change the order status. They would like to click a button and set the corresponding status from the browser.

 1. Open the **order-browse.xml** screen in the Studio

 2. Add a new button to the button panel (**drag and drop** it into the hierarchy of components)

 3. Set the following properties for the button:
   
    * **id: _btnNewStatus_**
    * **caption: _Set as New_**

 4. Click the **[>>]** button on the right side of the invoke field

 ![Adding Custom Behaviour](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/61_DEVELOPMENT_BEYOND_CRUD.png)

 5. The Studio will generate a method, that will be called on button click. Press **Ctrl+I** to save the changes and open the screen controller in your IDE

 6. CUBA extends the standard spring injection mechanism with the ability to inject CUBA related infrastructure and UI components. We will need to inject the datasource from our screen:

 ```java
    @Inject
    private CollectionDatasource<Order, UUID> ordersDs; 
 ```

 7. Let’s implement the onBtnNewStatusClick method, that was created by the Studio:

 ```java
    public void onBtnNewStatusClick(Component source) {
        Order selectedItem = ordersDs.getItem();
        if (selectedItem != null) {
            selectedItem.setStatus(OrderStatus.NEW);
            ordersDs.commit();
        }
    }
 ```

 8. **Open/Reopen** the Orders screen to see the mystery of hot deploy. Now our mechanics can work with maximum productivity

## 6.3 Business Logic Development

As the next step, let’s add [business logic](https://doc.cuba-platform.com/manual-latest/business_logic_recipes.html) to our system to calculate the order price when we save it in the edit screen. The amount will be based on the spare parts price and time spent by the mechanic.

 1. To use mechanic hourly rate and prices for parts, we’ll need to load this attribute, so we need to add it to the **order-view**. In order to change the view switch to the Studio, open the Entities section of the Studio navigation panel, select the **order-view** item and click **Edit**

 2. Include the **hourlyRate** and **price** for parts attributes to the view

 3. Click **OK** to save the view. From now we will have access to the _**hourlyRate**_ and _**price**_ attributes from the orders screens (editor and browser)

 ![Business Logic Development](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/62_DEVELOPMENT_BEYOND_CRUD.png)

 4. Go to the **MIDDLEWARE** section in the Studio

 5. Click **New - Service**

 6. Change the last part of Interface name to _**OrderService**_

 7. Click **OK**. The interface will be located in the global module, its implementation - in the core module. The [service](https://doc.cuba-platform.com/manual-latest/services.html) will be available for invocation for all clients that are connected to the middle tier of our application (web-client, portal, mobile clients or integration with third-party applications)

 8. Select the **OrderService** item in the navigation panel

 9. Click **IDE**
 
 ![Adding service](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/63_DEVELOPMENT_BEYOND_CRUD.png)

 10. In the Intellij IDEA, we’ll see the service interface, let’s add the amount calculation method to it:

 ```java
    BigDecimal calculateAmount(Order order);
 ```
 11. Go to OrderServiceBean using the green navigation icon at the left
 
 ![OrderServiceBean](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/64_DEVELOPMENT_BEYOND_CRUD.png)
 
 12. Implement the _caclulateAmount_ method

 ```java
@Service(OrderService.NAME)
    public class OrderServiceBean implements OrderService {

        @Override
        public BigDecimal calculateAmount(Order order) {
            BigDecimal amount = new BigDecimal(0);
            if (order.getHoursSpent() != null) {
                amount = amount.add(new BigDecimal(order.getHoursSpent())
                        .multiply(order.getMechanic().getHourlyRate()));
            }
            if (order.getParts() != null) {
                for (SparePart part : order.getParts()) {
                    amount = amount.add(part.getPrice());
                }
            }
            return amount;
        }
    }
 ```
 
 13. Go back to the Studio
 
 14. Select the **order-edit.xml** screen in the **GENERIC UI** section of the navigation panel
 
 15. Click **IDE**
 
 16. Go to the screen controller (**OrderEdit** class) 
 
 17. Add **OrderService** field to class and annotate it with @Inject annotation

 ```java
    @Inject
    private OrderService orderService;
 ```

 18. Override the _**preCommit()**_ method and invoke the calculation method of _**OrderService**_

 ```java
    @Override
    protected boolean preCommit() {
        Order order = getItem();
        order.setAmount(orderService.calculateAmount(order));
        return super.preCommit();
    }
 ```
 
 19. Restart your application using the **Run — Restart application** action from the Studio
 
 20. Open **Application — Orders** from the menu
 
 21. Open **editor screen** for any order
 
 22. Set **Hours Spent**
 
 23. Click **OK** to save order
 
 24. We can see a newly calculated value of the amount in the table

 ![Order amount calculated](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/65_DEVELOPMENT_BEYOND_CRUD.png)

 Now we can automatically calculate the price based on spare parts used and time elapsed as it was mentioned in our functional specification!

## 6.4 REST API

Often enterprise systems have more than one client. In our example, we have web client for our back office staff. In the future, we could come with an idea of having a portal and/or a mobile application for our customers. For this purpose, CUBA provides developers with the [generic REST API](https://doc.cuba-platform.com/manual-latest/rest_api_v2.html).

REST API is enabled by default in the web client, thus we can use it right now for a simple web page that will show the list of recent orders for a logged in user.

Our page will consist of login form and list of recent orders.

 1. Create orders.html and orders.js in web module: /modules/web/web/VAADIN/orders.html

 2. Add _jquery-3.1.1.min.js_ and _bootstrap.min.css_ prerequisites.

 ![VAADIN folder](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/66_DEVELOPMENT_BEYOND_CRUD.png)

 3. Let’s implement our page:

 ![Login screen](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/67_DEVELOPMENT_BEYOND_CRUD.png)
 
Our HTML form will consist of 2 fields: login and password. We will send login request to REST API on Submit button click:

 ```html
    <!DOCTYPE html>
    <html lang="en">
        <head>
            <script type="text/javascript" src="./jquery-3.1.1.min.js"></script>
            <script type="text/javascript" src="orders.js"></script>
            <link rel="stylesheet" href="bootstrap.min.css"/>
        </head>
        <body>
            <div style="width: 300px; margin: auto;">
                <h1>Bike Workshop</h1>

                <div id="loggedInStatus" style="display: none" class="alert alert-success">
                    Logged in successfully
                </div>
                <div id="loginForm">
                    <div class="form-group">
                        <label for="loginField">Login:</label>
                        <input type="text" class="form-control" id="loginField">
                    </div>
                    <div class="form-group">
                        <label for="passwordField">Password:</label>
                        <input type="password" class="form-control" id="passwordField">
                    </div>
                    <button type="submit" class="btn btn-default" onclick="login()">Submit</button>
                </div>

                <div id="recentOrders" style="display: none">
                    <h2>Orders</h2>
                    <ul id="ordersList"></ul>
                </div>
            </div>
        </body>
    </html>
 ```

 We will send login request according to OAuth protocol:

 ```js
var oauthToken = null;

    function login() {
        var userLogin = $('#loginField').val();
        var userPassword = $('#passwordField').val();
        console.log ( '#someButton was clicked' );
        $.post({
            url: 'http://localhost:8080/app/rest/v2/oauth/token',
            headers: {
                'Authorization': 'Basic Y2xpZW50OnNlY3JldA==',
                'Content-Type': 'application/x-www-form-urlencoded'
            },
            dataType: 'json',
            data: {grant_type: 'password', username: userLogin, password: userPassword},
            success: function (data) {
                oauthToken = data.access_token;
                $('#loggedInStatus').show();
                $('#loginForm').hide();
                loadRecentOrders();
            }
        })
    }
 ```

 If we successfully logged in, then we load the list of recent orders:

 ```js
    function loadRecentOrders() {
        $.get({
            url: 'http://localhost:8080/app/rest/v2/entities/workshop$Order?view=_local',
            headers: {
                'Authorization': 'Bearer ' + oauthToken,
                'Content-Type': 'application/x-www-form-urlencoded'
            },
            success: function (data) {
                $('#recentOrders').show();
                $.each(data, function (i, order) {
                    $('#ordersList').append("<li>" + order.description + "</li>");
                });
            }
        });
    }
 ```
 
 And if we try to log in using default login: admin and password: admin we will see our orders list:

 ![Login successful](https://github.com/cuba-platform/sample-workshop/wiki/screenshots/blob/master/screenshots/68_DEVELOPMENT_BEYOND_CRUD.png)

 That was the last requirement from the functional specification. Now the system is ready for production!

[finish →](Conclusion)