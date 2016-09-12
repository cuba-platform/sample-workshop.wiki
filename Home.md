# HOL Script

The detailed HOL script is available [here](https://github.com/aleksey-stukalov/workshop/blob/master/J1HOL2016-workshop.pdf).

# Code Snippets

## 6.2.1 Initialization of a New Record in Editor

initNewItem() method implementation in the OrderEdit screen:
```java
@Override
protected void initNewItem(Order item) {
    super.initNewItem(item);
    item.setStatus(OrderStatus.NEW);
}
```

## 6.2.3 Adding Custom Behavior

Inject the ordersDS datasource to the OrderBrowse screen controller:
```java
@Inject
private CollectionDatasource<Order, UUID> ordersDs;
```

onBtnNewStatusClick() method implementation:
```java
public void onBtnSetNewStatusClick(Component source) {
    Order o = ordersDs.getItem();
    if (o != null) {
        o.setStatus(OrderStatus.NEW);
        ordersDs.commit();
    }
}
```

onBtnSetInProgressStatusClick() method implementation:
```java
public void onBtnSetInProgressStatusClick(Component source) {
    Order o = ordersDs.getItem();
    if (o != null) {
        o.setStatus(OrderStatus.IN_PROGRESS);
        ordersDs.commit();
    }
}
```

onBtnSetReadyStatusClick() method implementation:
```java
public void onBtnSetReadyStatusClick(Component source) {
    Order o = ordersDs.getItem();
    if (o != null) {
        o.setStatus(OrderStatus.READY);
        ordersDs.commit();
    }
}
```

## 6.3 Business Logic Development

caclulateAmount() method implementation:
```java
@Override
public BigDecimal calculateOrderAmount(Order order) {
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
```

Injecting OrderService into OrderEditor:
```java
@Inject
private OrderService orderService;
```

Overriding the preCommit() method in OrderEditor:
```java
@Override
protected boolean preCommit() {
    getItem().setAmount(orderService.calculateOrderAmount(getItem()));
    return super.preCommit();
}
```

## 6.4 REST API

Login request:
```
http://localhost:8080/app/dispatch/api/login?u=admin&p=admin
```

Request all orders, which have the NEW(10) OrderStatus:
```
http://localhost:8080/app/dispatch/api/query.json?e=workshop$Order&q=select+o+from+workshop$Order+o+where+o.status=10&s=[INSERT YOUR SESSION ID FROM THE RESPONSE]
```