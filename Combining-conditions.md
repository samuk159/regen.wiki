# Combining conditions
Let's suppose you want to get the ice cream products that entered the warehouse this year. In SQL you would have to combine two conditions. By how can you do this with the Condition class if the GenericSpecification class receives just one condition? The Condition class has a conditions property, which is a list of other conditions. If you need to pass more than one condition just leave the root condition's field blank and pass the conditions in the root condition conditions property:
```json
    {
        "conditions": [
            {
                "field": "name",
                "conditionalOperator": "LIKE",
                "value": "Ice cream"
            },
            {
                "field": "entryDate",
                "conditionalOperator": "GREATER_THAN_OR_EQUAL_TO",
                "value": "2019-01-01T00:00:00.000Z"
            }
        ]
    }
```
Or programmatically:
```java
    Condition rootCondition = new Condition();
    
    Condition firstSubCondition = new Condition(
        "name", ConditionalOperator.LIKE, "Ice cream"
    );
    Condition secondSubCondition = new Condition(
        "entryDate", 
        ConditionalOperator.GREATER_THAN_OR_EQUAL_TO, 
        new Date()
    );
    
    rootCondition.getConditions().add(firstSubCondition);
    rootCondition.getConditions().add(secondSubCondition);
```
There is a shorter way of doing this. Using condition's method addCondition that can receive a condition instance or it's constructor arguments:
```java
    Condition rootCondition = new Condition();
    rootCondition.addCondition(
        "name", ConditionalOperator.LIKE, "Ice cream"
    );
    rootCondition.addCondition(
        "entryDate", 
        ConditionalOperator.GREATER_THAN_OR_EQUAL_TO, 
        new Date()
    );
```
## LogicalOperators
Now let's suppose you want to search the products with the name "Ice cream" and the ones with no name. Since we're talking about two conditions with the same field, the previous example won't return any record. Because it will create a query with the AND operator. In this case we need to use the OR operator. The Condition class has a logicalOperator property that indicates which logical operator to use when grouping it's sub conditions (the default value is AND). This is how you should use the OR operator:
```json
    {
        "logicalOperator": "OR"
        "conditions": [
            {
                "field": "name",
                "conditionalOperator": "LIKE",
                "value": "Ice cream"
            },
            {
                "field": "name",
                "conditionalOperator": "IS_NULL"
            }
        ]
    }
```
Or programmatically:
```java
    Condition rootCondition = new Condition();
    rootCondition.setLogicalOperator(LogicalOperator.OR);
    rootCondition.addCondition(
        "name", ConditionalOperator.LIKE, "Ice cream"
    );
    rootCondition.addCondition("name", ConditionalOperator.IS_NULL);
```
You can also pass the logicalOperator in the constructor of the Condition. Like this:
```java
    Condition rootCondition = new Condition(LogicalOperator.OR);
```
This tells regen to group the root condition's sub conditions by the OR operator.

Previous:
https://github.com/samuk159/regen/wiki/How-to-use-the-Condition-class