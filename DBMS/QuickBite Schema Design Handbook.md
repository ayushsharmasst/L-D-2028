---
title: QuickBite Schema Design Handbook

---

# QuickBite Schema Design Handbook

## Section 1 — Reading and Understanding the Business Requirements

A database schema describes the structure of the data a system stores and the rules that govern it. The first step in designing a schema is to understand the business well enough to explain what happens, what information each action depends on, and what the system must remember afterward.

In this handbook, we will build the schema for QuickBite, a food delivery service. Use the QuickBite business requirements document as the source for the exercise. This section shows how to turn its paragraphs into requirements that can guide the design.

## 1.1 Learning objectives

By the end of this section, you should be able to:

- Identify the actors involved in a business workflow.
- Express a business operation as an action with a purpose.
- Identify what information an operation uses, creates, or changes.
- Extract business rules from ordinary language.
- Distinguish current information from facts that must be preserved as they were at the time of an event.
- Recognize information that can be derived from other recorded facts.
- Separate confirmed requirements, unanswered questions, and features outside the release scope.

## 1.2 What is a business requirement?

A **business requirement** describes a capability the system must support or a condition it must satisfy. It comes from how the business works and what the people using the system need to accomplish.

Consider this requirement from the QuickBite brief:

> If a restaurant changes its menu price tomorrow, the price shown on yesterday’s order must stay the same.

This sentence gives us a testable requirement. If a paneer roll cost ₹120 when Ananya ordered it and the restaurant later changes the price to ₹140, Ananya’s order must still show ₹120 per roll.

A **design decision** describes how the system will satisfy a requirement. Recording the agreed unit price for each dish in an order is a design decision that follows from the requirement above. The exact table, column name, and data type will be chosen later.

| Level | QuickBite example |
|---|---|
| Business requirement | A menu price change must preserve the price shown on an earlier order. |
| Data implication | QuickBite must be able to retrieve the agreed unit price for each dish in that order. |
| Design decision | Store the agreed unit price with the facts about that dish in that order. |
| Implementation detail | Choose a column name, a numeric data type, and the appropriate constraints. |

Keeping these levels distinct helps us explain each design choice. If someone asks why the schema records an agreed unit price, we can point to the customer’s order history requirement.

## 1.3 Four things to look for while reading

| Concept | Definition | Question to ask | QuickBite example |
|---|---|---|---|
| **Actor** | A person, role, or system that performs an action or uses its result. | Who does this or needs the result? | A restaurant staff member changes a menu price. |
| **Business operation** | An action the business performs to achieve an outcome. | What happens? | Place an order. |
| **Data requirement** | A fact the system must receive, retain, retrieve, or calculate to support an operation. | What must the system know or remember? | The quantity and agreed unit price of each dish on the order. |
| **Business rule** | A condition that limits what the system considers valid. | What is required, allowed, or forbidden? | All dishes in one order must come from the same restaurant. |

A single sentence can contain several of these. “QuickBite may assign a delivery partner after the order is placed” describes an operation, establishes when it can happen, and tells us that an order may exist before an assignment does.

An actor is useful for understanding a workflow. Whether the database needs to keep records about that actor is a separate question. For example, support staff look up orders. The brief requires the system to support that lookup. It gives no requirement to record which staff member performed it.

## 1.4 Worked example — placing an order

Read the ordering requirements and extract the following facts:

1. A customer orders from one restaurant at a time.
2. An order contains at least one dish that is available at that restaurant.
3. Multiple portions of the same dish are shown together as a quantity.
4. QuickBite records when the order was placed, where it should be delivered, and the unit price agreed for each dish.

### What does checkout need to know?

Before creating the order, QuickBite needs to know which customer is ordering, which restaurant the order is for, which dishes were selected, and how many portions of each dish were requested. The operation uses the menu to check whether each dish belongs to that restaurant and is available at checkout.

### What must QuickBite remember afterward?

| Fact | What it describes |
|---|---|
| Customer, restaurant, time placed, delivery address, and initial status | The order as a whole |
| Selected dish, its quantity, and its agreed unit price | One distinct dish within that order |

This distinction matters when an order has several dishes. Ananya provides one delivery address for the whole order. She orders two paneer rolls and one lime soda, so there are two distinct dish selections, each with its own quantity and unit price.

A useful question is **“Can this value differ between two dishes in the same order?”** Quantity and agreed unit price can. The delivery address applies to the whole order. We will use this reasoning when deciding where each attribute belongs.

### Which rules control checkout?

| Phrase in the brief | Rule we can test |
|---|---|
| One restaurant at a time | Reject an order that mixes dishes from different restaurants. |
| At least one available dish | Reject an empty order. Every selected dish must be available when the order is placed. |
| The same dish is shown once with a quantity | Two portions of the same dish are represented as one selection with quantity `2`. |
| The agreed unit price must still appear on past orders | Changing a current menu price must preserve the earlier order’s agreed price. |

Notice that availability is checked **at checkout**. If Campus Kitchen marks lime soda unavailable tomorrow, yesterday’s order still includes the lime soda. The brief explicitly requires past orders to retain their references to unavailable dishes.

## 1.5 Current facts, historical facts, and derived values

### Current facts

A **current fact** describes the latest known state of something. A menu item’s current price and availability are examples. When Campus Kitchen raises the paneer roll price, the current price becomes ₹140. QuickBite uses that price for subsequent orders placed at the new price.

QuickBite also needs the current status of an order. The initial status is **Placed**, and the recorded status changes as the order progresses.

### Historical facts

A **historical fact** describes what was true for a particular event or transaction. Ananya agreed to pay ₹120 per roll when she placed her order. That price is a fact about her order. It remains meaningful after the menu price changes.

The delivery address follows the same principle. The address used for Ananya’s order belongs to that order. If she uses a different address the next time, support still needs to see where the earlier order was supposed to go.

| Fact | Value in the example | What happens later? |
|---|---|---|
| Current menu price of a paneer roll | ₹120 when Ananya orders | The restaurant can change it to ₹140. |
| Agreed unit price of a paneer roll on Ananya’s order | ₹120 | Ananya’s order continues to show ₹120. |
| Delivery address on Ananya’s order | Her hostel address | A different address on a future order has no effect on this order. |

A historical fact and a current fact can have the same value at checkout. They describe different things and can therefore change independently over time.

### Derived values

A **derived value** can be calculated from other facts. QuickBite’s order subtotal is derived by multiplying the quantity of each dish by its agreed unit price and adding the results.

| Dish | Quantity | Agreed unit price | Line subtotal |
|---|---:|---:|---:|
| Paneer roll | 2 | ₹120 | ₹240 |
| Lime soda | 1 | ₹60 | ₹60 |
| **Order subtotal** | | | **₹300** |

The quantity and agreed unit price are inputs. The line subtotal and order subtotal are results. For this exercise, we will calculate the results when needed. After the menu price changes, the calculation still uses the agreed unit prices from Ananya’s order.

## 1.6 Optional and mandatory information

A requirement can tell us **whether** a fact must exist and **when** it becomes necessary. Consider delivery assignment:

- When an order is placed, it may have no delivery partner.
- An order can have at most one assigned delivery partner.
- Before the order is marked **Out for delivery** or **Delivered**, a partner must have been assigned.
- A delivery partner can handle many orders over time.

The first two rules describe how many partners can be associated with an order. The third rule makes assignment mandatory in particular order states. Both ideas matter. A design that requires an assignment at checkout would prevent QuickBite from accepting a valid order. A design that allows a delivered order without an assigned partner would permit a state the brief forbids.

Read these rules in both directions. For **one order**, ask how many partners may be assigned. For **one partner**, ask how many orders they may handle. These answers will later determine the relationship’s cardinality and participation.

## 1.7 Explicit requirements, open questions, and scope

A good requirements analysis records where each rule came from. Some rules appear directly in the brief. Others follow from the meaning of the workflow. Some questions require clarification before they can become constraints.

| What the brief tells us | How to interpret it |
|---|---|
| Customers register with a name and phone number. | The system needs those facts. Phone number uniqueness is an open question, so we have no basis yet for enforcing it. |
| Different restaurants can sell dishes with the same name. | A dish name alone cannot identify a menu item across the platform. |
| An order has at most one assigned partner. | The exercise needs at most one assignment per order. Reassignment and assignment history are outside the launch scope. |
| Customers pay in cash when food arrives. | Cash on delivery is part of the workflow. The brief gives no requirement to track payment transactions or collection history. |
| Support needs to see an earlier order after a dish becomes unavailable. | Menu availability can change while the existing order continues to refer to the dish. |

The release scope also limits the model. The brief leaves out coupons, online payment records, saved addresses, and delivery or status history. Each would introduce its own operations, facts, and rules. For this exercise, the schema is complete when it supports the stated launch requirements.

## 1.8 Check your understanding

1. **Campus Kitchen updates its contact number. What kind of fact changes?**  
   The restaurant’s current contact number changes. The brief gives no requirement to retain the number that was in use when a past order was placed.

2. **Campus Kitchen changes the roll price to ₹140. How is this different from changing the phone number?**  
   Both update current facts. For the price, there is an additional requirement to preserve the agreed unit price on each earlier order.

3. **Ananya places a second order using a different address. Which address should support see on her first order?**  
   The hostel address she entered for the first order. The address describes the delivery destination for that specific order.

4. **Ananya orders two portions of the same dish. How many distinct dish selections does the order contain for that dish?**  
   One selection with a quantity of two. This rule will later help us decide what uniquely identifies a dish selection within an order.

5. **Can an order be valid with no delivery partner?**  
   Yes, when it is **Placed**. A partner is required before the order is marked **Out for delivery** or **Delivered**.

6. **A dish is available and appears on the platform. Is that enough to include it on any order?**  
   The dish must also belong to the restaurant selected for that order. Availability and restaurant ownership are separate checks.

## 1.9 Output of this section

At this point, we have an annotated brief. We can explain the main workflows, identify the facts QuickBite needs, and state the rules that distinguish valid data from invalid data. We also know which facts describe the current state, which belong to a specific order, and which can be calculated.

The next section consolidates these observations into a **business operation-to-data map**. We will list each operation and trace what it uses, creates, updates, or retrieves. That map will give us the evidence we need to group the facts and identify entities.

## Section 2 — Mapping Business Operations to Data

Section 1 showed how to read the QuickBite brief and extract actors, actions, facts, and rules. In this section, we turn those annotations into a **business operation-to-data map**. The map gives us a systematic way to discover what the database must support before we decide which tables to create.

By the end of this section, you should be able to take any operation in the brief and explain what information it needs, what it creates or changes, and how to tell whether it succeeded.

### 2.1 What is a business operation?

A **business operation** is an action carried out to achieve a specific outcome. An operation is usually easiest to name with a verb and an object: **register a customer**, **publish a menu item**, **place an order**, or **assign a delivery partner**.

An operation can act on several kinds of information. For example, placing an order uses an existing customer, an existing restaurant, and its existing menu. It creates a new order and records the dishes requested. It also establishes a starting status. This single operation gives us evidence about several parts of the eventual schema.

Some operations retrieve information. When customer support looks up an order, the operation succeeds by returning the relevant facts. It has no required change to the order. Include these operations in the map because they reveal which facts the schema must be able to retrieve together.

| Operation | Business outcome |
|---|---|
| Register a customer | QuickBite can identify the customer when they place an order. |
| Place an order | QuickBite has an order with its destination, requested dishes, quantities, and agreed unit prices. |
| Update a menu price | Future orders can use the new price. |
| Look up an earlier order | Support can see what the customer ordered, where it was going, and who was assigned. |

### 2.2 How to map an operation

For each operation, work through the following questions in order.

1. **What triggers it, and who performs it?**  
   Identify the business event or request. A customer submits an order. Restaurant staff update a menu price. QuickBite’s operations team assigns a partner.

2. **What information does it receive?**  
   List the values or selections supplied with the request. Checkout receives the selected restaurant, dishes, quantities, and delivery address. It also needs to know which customer is placing the order.

3. **Which existing facts does it use?**  
   Identify the records or values that must already be known. Checkout uses the selected restaurant’s menu, including each dish’s current price and availability.

4. **What conditions must hold?**  
   Extract the rules from the brief. Checkout needs at least one dish. Each selected dish must be available and belong to the selected restaurant.

5. **What does it create, update, or retrieve?**  
   Describe the result in business terms. Checkout records a new order and its dish selections. A menu update changes a current price. A support lookup retrieves recorded facts.

6. **What information must still be available afterward?**  
   Check whether an operation must preserve earlier facts. A menu price update leaves the agreed unit prices on previous orders available to support.

The distinction between **inputs** and **recorded facts** is important. The current menu price is an input to determining the price at checkout. The agreed unit price is a fact recorded for the resulting order. The same number can serve both purposes at that moment.

### 2.3 Extract the operations from the brief

Start with the business actions as described in the handout. The following map also includes the setup actions implied by the need to maintain restaurant and delivery-partner records. These are data requirements for the exercise. The brief does not specify who operates an onboarding screen or how those records enter the system.

#### Customer and restaurant setup

| Operation | Information used or received | Information created, updated, or retrieved |
|---|---|---|
| **Register a customer** | Customer name and phone number. | Record a customer who can later be associated with orders. |
| **Record a restaurant** | Restaurant name and contact number. | Record a restaurant that can have a menu and receive orders. |
| **Record a delivery partner** | Partner name and phone number. | Record a partner who can later be assigned to an order. |

The design will need a reliable way to refer to each customer, restaurant, and partner. At this stage, we can write **customer identity**, **restaurant identity**, and **partner identity** in the map. The next section will determine how to represent those identities. Names and contact details describe a person or business, and the brief does not establish that those values uniquely identify them.

#### Menu management and browsing

| Operation | Information used or received | Information created, updated, or retrieved |
|---|---|---|
| **Add a dish to a menu** | The restaurant, dish name, current selling price, and availability. | Record a distinct menu item belonging to that restaurant. |
| **Change a menu price** | The specific menu item and the new price. | Update the current selling price. Agreed unit prices on earlier orders remain available. |
| **Change dish availability** | The specific menu item and the new availability setting. | Update whether the dish can be ordered. The item remains available for reference by earlier orders. |
| **Browse a restaurant’s menu** | The selected restaurant. | Retrieve its dishes, current prices, and availability as needed for ordering. |

The phrase **“the specific menu item”** matters. Several restaurants may have a dish called “Paneer Roll.” A price change for Campus Kitchen’s paneer roll must target that restaurant’s item. The brief establishes that a name may repeat across restaurants. It does not establish that a restaurant can use each name only once.

#### Ordering and delivery

| Operation | Information used or received | Information created, updated, or retrieved |
|---|---|---|
| **Place an order** | Customer, restaurant, delivery address, selected menu items, quantities, current menu prices, and availability. | Record the order, the time placed, its **Placed** status, and each distinct dish with its quantity and agreed unit price. |
| **Assign a delivery partner** | An existing order and the identity of the selected partner. | Record the association between that order and that partner. |
| **Update order status** | The order, the requested status, and whether a partner has been assigned. | Update the current status. Both **Out for delivery** and **Delivered** require a partner. |

**Placed** comes from the checkout rule in the brief. It is set when the order is created. The time placed records when that business event occurred. A requested status such as **Delivered** comes later, during the status update operation.

The brief requires the latest status. The operation therefore changes the current status of the order. It gives no requirement to retain a timeline of status changes or to enforce additional transitions beyond the rules stated in the handout.

#### Customer support and operations lookups

| Operation | Information used or received | Information retrieved or derived |
|---|---|---|
| **Look up a specific order** | A way to identify the order. | The order’s delivery address, current status, assigned partner if present, and its dishes with quantities and agreed unit prices. |
| **Find orders waiting for a partner** | The set of orders to inspect. | Orders with no assigned partner. In this case, those orders must still be **Placed**, because both later statuses require an assignment. |
| **Calculate an order subtotal** | The quantity and agreed unit price for each dish on the order. | The sum of each quantity multiplied by its agreed unit price. |

An order lookup brings together information that describes different things. Support sees the order’s address, the names of the dishes, their agreed prices, and the assigned partner. The fact that these appear together on a screen does not tell us how to organize the underlying data. We will group them according to what each fact describes.

### 2.4 Trace one order through the operations

We can use Ananya’s order to test whether the map captures every relevant event. This is a trace of the business facts. Each step records what must be available before an action and what changes afterward.

#### Before checkout

QuickBite already knows Ananya, Campus Kitchen, and the two dishes on its menu.

| Menu item | Restaurant | Current unit price | Availability |
|---|---|---:|---|
| Paneer roll | Campus Kitchen | ₹120 | Available |
| Lime soda | Campus Kitchen | ₹60 | Available |

This is information the ordering operation reads. It is also information the restaurant can update independently.

#### After checkout

The order has order-level facts and dish-level facts.

| Order-level fact | Value |
|---|---|
| Customer | Ananya |
| Restaurant | Campus Kitchen |
| Delivery address | Ananya’s hostel address |
| Time placed | The time QuickBite records the order |
| Current status | Placed |
| Assigned partner | No assignment yet |

| Dish on this order | Quantity | Agreed unit price |
|---|---:|---:|
| Paneer roll | 2 | ₹120 |
| Lime soda | 1 | ₹60 |

The order and its selected dishes describe one checkout outcome. If QuickBite records the order but fails to record either dish, the saved result does not match the checkout request. If it records neither dish, it also violates the minimum of one dish. Later, when we discuss implementing checkout, we will use this requirement to explain why the order and all its dish selections should be saved together.

#### After partner assignment

QuickBite associates Ravi with Ananya’s order. Ravi’s name and phone number describe Ravi. The assignment records that **Ravi is the partner for this order**. Keeping these facts distinct lets QuickBite describe Ravi once even if he delivers many orders.

Assigning Ravi supplies the information required for a later status update to **Out for delivery** or **Delivered**. The assignment itself does not require the order’s current status to change automatically.

#### After the menu price changes

The current price of Campus Kitchen’s paneer roll becomes ₹140. The two agreed unit prices on Ananya’s order are still ₹120 and ₹60.

| Fact | Before the change | After the change |
|---|---:|---:|
| Current menu price of the paneer roll | ₹120 | ₹140 |
| Agreed unit price of the paneer roll on Ananya’s order | ₹120 | ₹120 |
| Ananya’s derived order subtotal | ₹300 | ₹300 |

A support lookup can still reconstruct the order using the quantities and agreed unit prices recorded at checkout.

### 2.5 Group the facts by what they describe

Now review the operation map and ask **“What does this fact describe?”** The answer guides us toward groups of related data. These groups are candidates for the next section’s entity and attribute decisions.

| Group of facts | Examples | Test for deciding whether a fact belongs here |
|---|---|---|
| **Customer information** | Customer identity, name, phone number | Does the fact describe the customer across their orders? |
| **Restaurant information** | Restaurant identity, name, contact number | Does the fact describe the restaurant across its menu items and orders? |
| **Menu item information** | Item identity, owning restaurant, name, current price, current availability | Can restaurant staff maintain this fact for a dish independently of any one order? |
| **Order information** | Order identity, customer, restaurant, time placed, delivery address, current status, assigned partner if present | Does the fact apply to the order as a whole? |
| **Information about a dish on an order** | Order, menu item, quantity, agreed unit price | Could this fact vary for the same dish across orders or between dishes within one order? |
| **Delivery partner information** | Partner identity, name, phone number | Does the fact describe the partner across deliveries? |

Three distinctions from the map are especially important:

- **Customer versus order.** The customer’s phone describes the customer. The delivery address entered at checkout describes the destination of a particular order.
- **Menu item versus dish on an order.** The current price describes a menu item. The agreed unit price and ordered quantity describe that menu item’s inclusion in a particular order.
- **Delivery partner versus assignment.** The contact number describes Ravi. The association with Ananya’s order tells us which delivery he is responsible for.

This grouping also gives us an early way to spot redundant data. If Ravi delivers 50 orders, his current phone number is still one fact about Ravi. Copying it into all 50 order records creates 50 places where the same fact could be changed inconsistently. The same issue arises if a restaurant’s current contact number is copied into every order it receives.

### 2.6 Validate the operation map against the brief

Before using the map to design entities, walk through each requirement and check that the map accounts for it.

| Requirement to test | Operation or fact that supports it |
|---|---|
| A customer can order several times and choose a different address each time. | Each checkout records its own delivery address for that order and identifies the customer who placed it. |
| A restaurant can make a dish unavailable without losing earlier order references. | An availability update changes the menu item’s current setting while retaining the item. |
| One order cannot mix dishes from different restaurants. | Checkout uses the selected restaurant and checks the ownership of every selected item. |
| Multiple portions of one dish appear together. | Checkout records one selection per distinct dish with a quantity. |
| An order can exist before a delivery partner is assigned. | Checkout creates the order first. Assignment is a separate operation that can happen later. |
| Support can calculate a past order’s subtotal after a price change. | Each dish selection retains its own quantity and agreed unit price. |

A useful test is to reverse the analysis: pick a fact in the map and ask which operation or requirement needs it. Then pick a requirement and ask which facts make it possible. If either question has no answer, return to the brief and check for an overlooked detail or an assumption.

### 2.7 Check your understanding

1. **A restaurant raises the paneer roll price. Which operation changes the menu, and which earlier facts must remain retrievable?**  
   The menu price update changes the current price of the menu item. Earlier orders must still show their agreed unit prices.

2. **Why does the support lookup belong in the operation map even though it does not change an order?**  
   It tells us which pieces of information need to be retrievable together. A schema that loses the agreed price or the original delivery address cannot support the lookup correctly.

3. **Suppose a customer submits two portions of the same dish. Does checkout produce two distinct dish selections?**  
   Checkout produces one selection for that dish with quantity two. The quantity captures the number of portions.

4. **Why do we distinguish “assign a partner” from “update the order status”?**  
   Assignment establishes who is responsible for the delivery. A status update records the current stage of the order. The brief makes assignment a prerequisite for certain statuses, so the operations are related.

5. **Why is `subtotal` listed as an output even though we plan to compute it?**  
   It is information the business needs to retrieve. Recording it in the operation map makes the requirement visible and tells us which input facts must be available for the calculation.

### 2.8 Output of this section

We now have an inventory of QuickBite’s business operations, a map of the data each operation uses or changes, and six groups of facts. We have traced one order from checkout to assignment and verified what happens when its menu price changes.

The next section will use those groups to **identify entities and define what one row represents**. In particular, we will explain why a menu item and a dish on a specific order need separate representations, and how that choice affects attributes and keys.

## Section 3 — From Groups of Facts to Entities, Attributes, and Keys

Section 2 grouped QuickBite’s data by what each fact describes. In this section, we turn those groups into a draft relational schema. For every proposed table, we will answer three questions:

1. What does one row represent?
2. Which facts belong on that row?
3. How do we uniquely identify the row?

By the end, we will have six draft tables and a reason for every column. The next section will connect them using foreign keys and specify the relationships and business constraints in full.

### 3.1 Entities, instances, attributes, and relations

An **entity** is a distinguishable person, object, event, or association that the business needs to represent. A particular customer, a menu item, and a placed order are all examples.

An **entity type** describes a class of similar entities, such as `Customer`. An **entity instance** is one particular member of that type, such as Ananya. An **attribute** describes a property of an entity or association. Ananya’s name is a value of the `name` attribute for one customer.

In a relational design, a **relation** organizes facts with a defined set of attributes. We represent the relation as a table. Its attributes become columns, and each tuple is represented as a row. For example, one row of `Customer` represents one registered customer.

| Concept | Example |
|---|---|
| Entity type | `Customer` |
| Entity instance | Ananya’s customer record |
| Attribute | `name` |
| Attribute value | Ananya |
| Table | `Customer`, which holds the customer rows |

Some tables represent relationships. `OrderItem` will represent the inclusion of a particular menu item in a particular order. That inclusion has facts of its own, such as the quantity ordered.

### 3.2 Decide what one row represents

Before choosing columns, write a sentence beginning with **“One row represents…”**. This is the table’s **row grain**. It tells us the level of detail at which the table stores facts.

Consider Ananya’s checkout. She places one order, requests two distinct dishes, and receives three portions in total. These are three different ways of counting the same transaction:

| Level of detail | Count | What is being counted? |
|---|---:|---|
| Order | 1 | Ananya’s checkout from Campus Kitchen |
| Distinct dish on that order | 2 | Paneer roll and lime soda |
| Individual portion | 3 | Two portions of paneer roll and one portion of lime soda |

The brief says multiple portions of the same dish appear together with a quantity. That gives us **one row per distinct dish on an order** for `OrderItem`. Ananya’s order therefore needs one `Orders` row and two `OrderItem` rows. The two paneer rolls are represented by `quantity = 2` on one row.

Row grain also helps place attributes. Ask whether the value can differ between rows at the proposed grain. A delivery address applies to the order as a whole. A quantity can differ between the paneer roll and lime soda on that order. Those facts belong at different levels of detail.

### 3.3 Decide what becomes an entity and what becomes an attribute

Use these questions to evaluate a group of facts:

1. **Does the business need to distinguish individual instances?**  
   QuickBite needs to distinguish Campus Kitchen from every other restaurant.

2. **Does the thing have facts of its own?**  
   A restaurant has a name and a contact number. A menu item has a name, current price, availability, and an owning restaurant.

3. **Can the system refer to the same instance in multiple operations?**  
   A partner can be recorded before receiving an assignment and can be assigned to many orders over time. The same menu item can be updated, browsed, and ordered repeatedly.

4. **Is the information a property of something we already identified?**  
   A delivery address describes where a particular order is going. The brief requires one destination per order and leaves saved addresses outside the launch. We can therefore represent the destination as an order attribute.

5. **Does an association have facts of its own?**  
   The association between an order and a menu item has a quantity and an agreed unit price. QuickBite needs a separate row for each such association.

These questions depend on the requirements. For this brief, a single `delivery_address` text value is sufficient because support needs to retrieve the address entered at checkout. A requirement to filter orders by postal code would give us a reason to model address components explicitly.

### 3.4 Choose keys from the business rules

A **superkey** is a set of attributes whose values uniquely identify a row. A **candidate key** is a minimal superkey. If you remove any attribute from it, the remaining attributes can no longer guarantee uniqueness. A **primary key** is the candidate key we choose as the table’s main row identifier. Every primary key value must be present and unique within its table.

A **composite key** consists of more than one attribute. In QuickBite, `(order_id, menu_item_id)` is a candidate key for an order line:

- `order_id` alone can appear on several lines because one order can contain several dishes.
- `menu_item_id` alone can appear on several lines because the same dish can be ordered repeatedly.
- The pair appears at most once because each dish is listed once per order, with its number of portions held in `quantity`.

The pair is therefore both unique and minimal under the stated business rule. We choose it as the primary key of `OrderItem`.

A **surrogate key** is an identifier introduced by the design. It has no business meaning beyond identifying a record. We use identifiers such as `customer_id` and `restaurant_id` because the brief gives us no stable, guaranteed-unique natural identifier for each customer or restaurant. A name may be shared and a phone number may change. Even if all the phone numbers in a sample happen to differ, that sample does not establish a uniqueness rule for future data.

A **foreign key** references a key in another table. For example, `customer_id` in `Orders` refers to the customer who placed the order. In this section we identify such columns where the brief gives us the relationship. The next section will specify the referenced tables, cardinalities, and participation constraints.

### 3.5 Build the six draft tables

#### 1. `Customer`

**One row represents one registered QuickBite customer.**

| Attribute | Why we need it |
|---|---|
| `customer_id` | Identifies the customer across multiple orders. It is the primary key. |
| `name` | Stores the customer’s registered name. |
| `phone` | Stores the customer’s contact number from registration. |

Ananya can place several orders. Each order will refer to the same customer identity. Her delivery address is supplied at checkout and can vary between orders, so it belongs in `Orders`.

#### 2. `Restaurant`

**One row represents one restaurant recorded by QuickBite.**

| Attribute | Why we need it |
|---|---|
| `restaurant_id` | Identifies the restaurant across its menu and orders. It is the primary key. |
| `name` | Stores the restaurant’s name. |
| `phone` | Stores the restaurant’s current contact number. |

The contact number describes the restaurant. Recording it here gives the business one place to update it when it changes.

#### 3. `MenuItem`

**One row represents one dish listed by one restaurant.**

| Attribute | Why we need it |
|---|---|
| `menu_item_id` | Identifies the specific menu item. It is the primary key. |
| `restaurant_id` | Records which restaurant owns the item. |
| `name` | Stores the dish name displayed on the menu. |
| `current_price` | Stores the current selling price used when a new order is placed. |
| `is_available` | Records whether the item can currently be ordered. |

Campus Kitchen and another restaurant can both sell a paneer roll. Their listings are distinct menu items because the businesses can set their prices and availability independently. The order line will refer to the specific menu item that was selected.

If Campus Kitchen marks lime soda unavailable, the `MenuItem` row remains present with its availability updated. Earlier order lines can still refer to that row.

#### 4. `DeliveryPartner`

**One row represents one delivery partner recorded by QuickBite.**

| Attribute | Why we need it |
|---|---|
| `delivery_partner_id` | Identifies the partner across assignments. It is the primary key. |
| `name` | Stores the partner’s name. |
| `phone` | Stores the partner’s current contact number. |

Ravi can handle many orders. His contact details belong on his partner record. The fact that he is assigned to a particular order is represented by that order’s reference to him.

#### 5. `Orders`

**One row represents one order placed by one customer with one restaurant.**

| Attribute | Why we need it |
|---|---|
| `order_id` | Identifies the order for assignment, updates, and support lookup. It is the primary key. |
| `customer_id` | Identifies the customer who placed the order. |
| `restaurant_id` | Identifies the restaurant the customer ordered from. |
| `delivery_partner_id` | Identifies the assigned partner when one exists. It can be absent at checkout. |
| `placed_at` | Records when the order was placed. |
| `delivery_address` | Preserves the address entered for this order. |
| `status` | Records the current stage of the order. |

The selected restaurant is part of the order placed at checkout. We will use it when validating that every selected menu item belongs to that restaurant. One order has one destination, one placement time, and one current status, even when it contains several dishes.

For this launch, recording the assigned partner on the order is sufficient because the brief gives each order at most one assignment and excludes assignment history.

#### 6. `OrderItem`

**One row represents one distinct menu item selected on one order.**

| Attribute | Why we need it |
|---|---|
| `order_id` | Identifies the order the line belongs to. It is part of the primary key. |
| `menu_item_id` | Identifies which menu item was selected. It is part of the primary key. |
| `quantity` | Records how many portions were ordered. |
| `unit_price_at_order` | Preserves the agreed price per portion at checkout. |

`OrderItem` is an **associative entity** because it represents the association between an order and a menu item. It is also dependent on those records. An order line only makes sense for an existing order and an existing menu item. The composite primary key reflects that its identity is determined by the pair.

The order line’s price and quantity describe the association. A menu item can appear on several orders at different agreed prices. Two different items on the same order can also have different quantities.

### 3.6 From the operation map to the draft schema

The design started with groups of business facts. The following changes give those facts a row structure and an identity:

| Design step | Result |
|---|---|
| Give customers, restaurants, and delivery partners independent identities. | Introduce `Customer`, `Restaurant`, and `DeliveryPartner` with their own primary keys. |
| Give each restaurant’s dish listing an identity. | Introduce `MenuItem` with its own primary key and a reference to the owning restaurant. |
| Record a checkout as a single event. | Introduce `Orders` for the customer, restaurant, time, destination, status, and optional partner assignment. |
| Represent each distinct dish within a checkout. | Introduce `OrderItem`, whose key is `(order_id, menu_item_id)`. |
| Represent facts about existing records using their identifiers. | Keep a customer’s phone on `Customer` and link the order to the customer using `customer_id`. Apply the same reasoning to restaurant and partner contact details. |
| Distinguish current facts from checkout facts. | Put `current_price` on `MenuItem` and `unit_price_at_order` on `OrderItem`. Put the destination entered at checkout on `Orders`. |
| Identify values that can be derived. | Compute the order subtotal from `quantity × unit_price_at_order` for each line. |

Here is the resulting draft in relational notation. Each line names a table and its attributes.

    Customer(customer_id, name, phone)
    Restaurant(restaurant_id, name, phone)
    MenuItem(menu_item_id, restaurant_id, name, current_price, is_available)
    DeliveryPartner(delivery_partner_id, name, phone)
    Orders(order_id, customer_id, restaurant_id, delivery_partner_id,
           placed_at, delivery_address, status)
    OrderItem(order_id, menu_item_id, quantity, unit_price_at_order)

| Table | Primary key |
|---|---|
| `Customer` | `customer_id` |
| `Restaurant` | `restaurant_id` |
| `MenuItem` | `menu_item_id` |
| `DeliveryPartner` | `delivery_partner_id` |
| `Orders` | `order_id` |
| `OrderItem` | `(order_id, menu_item_id)` |

### 3.7 Check the draft using Ananya’s order

Choose illustrative IDs so we can trace the same facts across rows. Suppose Ananya is customer `42`, Campus Kitchen is restaurant `7`, and the order ID is `101`. Let menu item `18` be the paneer roll and menu item `19` be the lime soda.

At checkout, the order has these values. `NULL` means there is no partner assignment recorded for the order yet.

| `order_id` | `customer_id` | `restaurant_id` | `delivery_partner_id` | `placed_at` | `delivery_address` | `status` |
|---:|---:|---:|---|---|---|---|
| 101 | 42 | 7 | `NULL` | 12:30 p.m. on the order date | Ananya’s hostel address | Placed |

The two order lines are:

| `order_id` | `menu_item_id` | `quantity` | `unit_price_at_order` |
|---:|---:|---:|---:|
| 101 | 18 | 2 | ₹120 |
| 101 | 19 | 1 | ₹60 |

Now apply two operations from Section 2:

1. **Assign Ravi.** If Ravi’s `delivery_partner_id` is `9`, set `Orders.delivery_partner_id` to `9` for order `101`. The assignment changes one order-level fact.
2. **Raise the roll price.** Set `MenuItem.current_price` to ₹140 for menu item `18`. The order line `(101, 18)` still carries its agreed unit price of ₹120, so the subtotal calculated from the two lines is still ₹300.

This example shows how the row definitions and keys let us target each change precisely. It also raises the question for the next section: which rules must we enforce so that the IDs connect valid records? For example, a menu item can exist and still belong to a different restaurant from the one recorded on order `101`.

### 3.8 Check your understanding

1. **Why does a dish name alone make a poor primary key for `MenuItem`?**  
   Different restaurants can use the same name for separate listings. Those listings can have different prices and availability.

2. **Why is `order_id` sufficient to identify an `Orders` row but insufficient to identify an `OrderItem` row?**  
   Each order has one header row. An order can contain several distinct dishes, so several order lines can share that order ID.

3. **Could `quantity` be stored in `MenuItem`?**  
   The quantity in this case is the number of portions requested on a particular order. The same dish can be ordered in different quantities, so the value belongs on `OrderItem`.

4. **Why can a restaurant exist before it receives its first order?**  
   QuickBite records restaurants and maintains their menus independently of checkout. A restaurant therefore has its own row and identity before any order refers to it.

5. **What requirement justifies two price attributes?**  
   The restaurant needs to update its current menu price. Support also needs to retrieve the unit price agreed on an earlier order. The attributes describe those two facts at their respective levels.

### 3.9 Output of this section

We now have six draft relations, an explicit row definition for each, a reason for each attribute, and a primary key for every relation. We can represent Ananya’s checkout as one order and two order lines and explain which rows change when a partner is assigned or a menu price is updated.

In the next section, we will draw the **ER diagram**, specify each foreign key, and use minimum and maximum participation to distinguish rules such as **every order has one customer** and **an order can have zero or one assigned partner**.

## Section 4 — Relationships, Cardinality, and Foreign Keys

Section 3 defined six QuickBite tables and established what one row represents in each. This section connects those tables. We will derive each relationship from the business brief, specify how many records may participate, and translate those rules into foreign keys and other constraints.

By the end of this section, you should be able to take a sentence such as “an order can be placed before a delivery partner is assigned” and explain exactly how that sentence affects the ER diagram and the relational schema.

### 4.1 What is a relationship?

A **relationship** is an association between entity instances. For example:

- Ananya **places** order `101`.
- Campus Kitchen **lists** the paneer roll.
- Ravi **is assigned to** order `101`.

A **relationship type** describes the pattern shared by these associations. `Customer places Orders` is a relationship type. Ananya placing order `101` is one instance of that relationship.

A useful way to discover relationships is to return to the operation map and look for actions that connect two business objects. Placing an order connects a customer to an order. Assigning a partner connects a delivery partner to an order. Checkout also connects an order to each dish it contains.

### 4.2 Cardinality and participation

**Cardinality** describes how many instances on one side of a relationship can be associated with an instance on the other side. In this handbook, we write the **minimum and maximum** explicitly. The maximum distinguishes relationships such as one-to-one, one-to-many, and many-to-many. The minimum tells us whether participation is optional or mandatory.

| Notation | Meaning | QuickBite example |
|---|---|---|
| `0..1` | Zero or one | An order can have no assigned partner or one assigned partner. |
| `1..1` | Exactly one | Every order belongs to exactly one customer. |
| `0..*` | Zero or many | A registered customer may have no orders yet or may place several. |
| `1..*` | One or many | Every placed order contains at least one distinct dish. |

**Mandatory participation** means the minimum is at least one. Every order must participate in the customer relationship because every order needs a customer.

**Optional participation** means the minimum is zero. A customer can register before placing their first order, so a customer’s participation in that same relationship is optional.

Always read a relationship in both directions:

1. For one customer, how many orders can exist? **Zero or many.**
2. For one order, how many customers can be associated with it? **Exactly one.**

Saying “customer to order is one-to-many” tells us the maximum on each side. Writing `0..*` and `1..1` also tells us whether records can exist before the relationship is established.

### 4.3 Derive QuickBite’s relationships from the brief

The table below gives both directions for every relationship in the draft schema. Read the middle columns as complete questions. For example, in the first row, ask “For one customer, how many orders?” and “For one order, how many customers?”

| Relationship | For one instance on the left, how many on the right? | For one instance on the right, how many on the left? | Reason |
|---|---:|---:|---|
| `Customer` places `Orders` | `0..*` | `1..1` | A customer can register before ordering. Each order is placed by one customer. |
| `Restaurant` lists `MenuItem` | `0..*` | `1..1` | A restaurant can be recorded before its menu is populated. Each menu item belongs to one restaurant. |
| `Restaurant` receives `Orders` | `0..*` | `1..1` | A restaurant can exist before its first order. A customer orders from one restaurant at a time. |
| `DeliveryPartner` handles `Orders` | `0..*` | `0..1` | A partner can have no assignments or handle many orders over time. An order can start without a partner and has at most one assignment. |
| `Orders` contains `OrderItem` | `1..*` | `1..1` | A placed order contains at least one distinct dish. Each order line belongs to one order. |
| `MenuItem` appears in `OrderItem` | `0..*` | `1..1` | A listed dish may never be ordered or may appear on many orders. Each order line identifies one menu item. |

Read the delivery relationship together with the status rule. `0..1` describes the possibilities across all orders. For an order whose status is **Out for delivery** or **Delivered**, the brief requires exactly one assigned partner. That conditional requirement will need an additional constraint.

### 4.4 Translate one-to-many relationships into foreign keys

A **foreign key** is a constraint on one or more columns that requires a reference to match a key in another table. It enforces **referential integrity**, which means a reference points to an existing record when a value is present.

In a one-to-many relationship, the foreign key normally goes on the **many** side. One customer can place many orders, so each order stores the ID of its customer.

Suppose `Customer` contains these rows:

| `customer_id` | `name` |
|---:|---|
| 42 | Ananya |
| 43 | Kabir |

Then `Orders` could contain:

| `order_id` | `customer_id` |
|---:|---:|
| 101 | 42 |
| 102 | 42 |
| 103 | 43 |

`customer_id = 42` can appear twice in `Orders`, because the business allows Ananya to place several orders. If an order specifies `customer_id = 99` and there is no matching customer, the foreign key rejects that reference.

Two constraints work together here:

- The **foreign key** requires a supplied customer ID to match an existing customer.
- **`NOT NULL`** requires every order to supply a customer ID.

The referenced key uniquely identifies the customer, so each order has exactly one customer. The foreign key column can repeat across orders, which gives one customer many orders.

The same pattern applies to `MenuItem.restaurant_id` and `Orders.restaurant_id`. Each column references an existing restaurant, and each is mandatory.

### 4.5 Resolve the many-to-many relationship between orders and dishes

Before introducing `OrderItem`, consider the conceptual relationship between an order and the menu items it contains:

- One order contains one or more menu items.
- One menu item can appear on zero or many orders.

The maximum is many in both directions, so this is a **many-to-many relationship**.

Suppose the system stored the selected menu items directly in `Orders`. Fixed columns such as `item_1`, `item_2`, and `item_3` would impose an artificial three-item limit. A comma-separated list would put several menu item references in one value, making it difficult to enforce a foreign key for each selection and to associate each item with its own quantity and agreed unit price.

A **junction table** represents each association as a row. Our junction table is `OrderItem`. Its two references turn the original many-to-many relationship into two one-to-many relationships:

1. One order has one or more order lines. Every order line belongs to one order.
2. One menu item can appear on many order lines over time. Every order line refers to one menu item.

| `order_id` | `menu_item_id` | `quantity` | `unit_price_at_order` |
|---:|---:|---:|---:|
| 101 | 18 | 2 | ₹120 |
| 101 | 19 | 1 | ₹60 |
| 102 | 18 | 1 | ₹140 |

These rows demonstrate both directions. Order `101` contains menu items `18` and `19`. Menu item `18` appears in orders `101` and `102`. Its quantity and agreed unit price differ between the two orders.

The schema changes are precise:

- `OrderItem.order_id` becomes a foreign key to `Orders.order_id`.
- `OrderItem.menu_item_id` becomes a foreign key to `MenuItem.menu_item_id`.
- Both columns are mandatory and together form the primary key.
- `quantity` and `unit_price_at_order` remain on the order line because they describe that specific order–item pair.

If someone tries to add `(101, 18)` a second time, the primary key rejects the duplicate. If the checkout request calls for three portions of that dish, it represents them as one line with `quantity = 3`.

### 4.6 Model the optional delivery assignment

The `Orders` table holds one `delivery_partner_id` column. That column can be empty when the order is placed. Once QuickBite assigns Ravi, the column contains his ID.

| Situation | `status` | `delivery_partner_id` | Valid for QuickBite? |
|---|---|---|---|
| Order just placed | Placed | `NULL` | Yes |
| Partner assigned while order is still placed | Placed | `9` | Yes, if partner `9` exists |
| Order is out for delivery with a partner | Out for delivery | `9` | Yes, if partner `9` exists |
| Order marked delivered without a partner | Delivered | `NULL` | No |
| Order references a partner who does not exist | Placed | `999` | No |

Each rule has a different role:

- The single `delivery_partner_id` column holds at most one assigned partner per order.
- Allowing `NULL` lets an order exist before assignment.
- The foreign key requires any supplied partner ID to refer to an existing `DeliveryPartner` row.
- A status-dependent check requires a partner when the status is **Out for delivery** or **Delivered**.

This is still a one-to-many relationship overall. An order has at most one partner, and the same partner ID can appear on many orders. QuickBite’s launch requirements do not call for a separate assignment table because the schema only needs the current assignment and has no assignment attributes or history to retain.

### 4.7 Draw the ER diagram

An **entity–relationship diagram**, or **ER diagram**, shows the entities and their relationships. The diagram is a visual summary of the rules we have already derived.
```mermaid
erDiagram
    CUSTOMER ||--o{ ORDERS : places
    RESTAURANT ||--o{ MENU_ITEM : lists
    RESTAURANT ||--o{ ORDERS : receives
    DELIVERY_PARTNER o|--o{ ORDERS : handles
    ORDERS ||--|{ ORDER_ITEM : contains
    MENU_ITEM ||--o{ ORDER_ITEM : "appears in"
```


In this notation, a circle means the minimum is zero, a bar means one, and the crow’s foot indicates many. The symbols beside a table tell you how many rows in **that table** can be associated with one row at the other end.

For example, on the line between `CUSTOMER` and `ORDERS`, the circle and crow’s foot beside `ORDERS` mean that one customer can have zero or many orders. The two bars beside `CUSTOMER` mean that one order must have exactly one customer.

The diagram shows the overall `0..1` delivery assignment. The conditional rule for **Out for delivery** and **Delivered** is part of the schema constraints alongside the diagram.

### 4.8 Annotate the relational schema

The six draft tables now have explicit primary keys and foreign keys. `PK` identifies a primary key, `FK` identifies a foreign key, and `→` gives the referenced table and column.

| Table | Primary key | Foreign keys |
|---|---|---|
| `Customer` | `customer_id` | — |
| `Restaurant` | `restaurant_id` | — |
| `MenuItem` | `menu_item_id` | `restaurant_id` → `Restaurant.restaurant_id`, required |
| `DeliveryPartner` | `delivery_partner_id` | — |
| `Orders` | `order_id` | `customer_id` → `Customer.customer_id`, required. `restaurant_id` → `Restaurant.restaurant_id`, required. `delivery_partner_id` → `DeliveryPartner.delivery_partner_id`, optional. |
| `OrderItem` | `(order_id, menu_item_id)` | `order_id` → `Orders.order_id`, required. `menu_item_id` → `MenuItem.menu_item_id`, required. |

Here are the changes from the end of Section 3:

1. We gave each reference column an explicit target.
2. We marked each reference as mandatory or optional.
3. We confirmed that both columns of the `OrderItem` primary key are also foreign keys.
4. We specified minimum and maximum participation in both directions for each relationship.
5. We identified business rules that require more than ordinary foreign keys.

### 4.9 Identify the rules that need additional enforcement

A foreign key checks whether a referenced row exists. Some QuickBite rules ask a different question. The schema must account for those rules explicitly.

#### Rule 1 — Every placed order contains at least one line

The foreign key from `OrderItem` to `Orders` guarantees that each line has a valid parent order. The reverse condition asks whether every placed order has at least one child line. That check requires looking at the order and its lines together.

For QuickBite, checkout should create the order and all selected lines in one transaction, with at least one valid line required before checkout succeeds. If the system allows order lines to be removed later, that operation must also preserve the minimum of one line for a placed order.

#### Rule 2 — Every selected dish belongs to the order’s restaurant

Suppose order `101` belongs to Campus Kitchen. Another restaurant’s burger is a real row in `MenuItem`. An order line pointing to order `101` and that burger can satisfy both individual foreign keys:

- Order `101` exists.
- The burger’s menu item exists.

The pair still violates the business rule. Checkout must compare `Orders.restaurant_id` with `MenuItem.restaurant_id` for every selected item. This comparison validates the relationship between two referenced records.

#### Rule 3 — A dish must be available when checkout is accepted

An existing menu item can be marked unavailable. Its foreign key remains valid because the row still exists. Checkout must check current availability when accepting a new order. Later changes to availability affect subsequent checkouts, while earlier orders continue to refer to the item.

#### Rule 4 — Later delivery statuses require a partner

This rule can be checked using two columns on the same `Orders` row. If the status is **Out for delivery** or **Delivered**, `delivery_partner_id` must be present. The foreign key then verifies that the supplied partner exists.

#### Rule 5 — Each recorded dish has a positive quantity

A placed order line represents at least one portion of a dish. `quantity` must be a positive whole number. A row-level constraint can reject values such as `0` and `-2`. The composite key separately enforces one line per distinct dish on an order.

| Business rule | What enforces it in the design? |
|---|---|
| Each order belongs to an existing customer. | Required `customer_id` plus a foreign key. |
| One dish appears once per order. | Composite primary key on `(order_id, menu_item_id)`. |
| Quantity is positive. | Row-level constraint on `quantity`. |
| Out-for-delivery and delivered orders have an assigned partner. | A check involving `status` and `delivery_partner_id`, plus the partner foreign key. |
| Every placed order contains at least one line. | Validate the order and its lines together at checkout and preserve the rule in any later operation that removes lines. |
| Each selected dish belongs to the chosen restaurant and is available at checkout. | Validate the order’s restaurant against each selected menu item and check the item’s current availability. |

### 4.10 Check your understanding

1. **Can Kabir register before he places his first order?**  
   Yes. The number of orders for one customer is `0..*`.

2. **Can two different orders refer to Ravi?**  
   Yes. One delivery partner can handle many orders over time. The partner ID can repeat in `Orders`.

3. **Why does an order line need two foreign keys?**  
   It represents the inclusion of a specific menu item in a specific order. Both referenced records must exist.

4. **Can a valid order contain three portions of one dish and have only one `OrderItem` row?**  
   Yes. One row with `quantity = 3` represents the three portions. The minimum applies to distinct order lines.

5. **Does a `NULL` partner ID mean the order is invalid?**  
   An order in **Placed** status can have a `NULL` partner ID. An order in **Out for delivery** or **Delivered** must have a partner.

6. **Can an order line pass both foreign key checks and still violate a business rule?**  
   Yes. It can reference an existing order and an existing dish from a different restaurant. The same-restaurant rule needs its own validation.

### 4.11 Output of this section

We now have a six-table relational design with primary keys, explicit foreign keys, and an ER diagram that shows

## Section 5 — Functional Dependencies, Attribute Closure, and Normalization

Section 4 produced a six-table QuickBite design with primary keys, foreign keys, and an ER diagram. We will now verify the design using the flat `OrderDetails` example from the Schema Design II lecture. Starting with a single record of everything support might want to see, we will derive the dependencies, find the candidate key, and decompose the data through 1NF, 2NF, and 3NF.

The exercise brings us back to the six tables from the ER model. The difference is that we can now explain **which dependency justifies each split, which facts belong together, and how to reconstruct the original information after the split**.

### 5.1 Start with a flat `OrderDetails` design

Imagine an early QuickBite prototype stores each order in one record. It includes the customer’s name and phone, the restaurant’s name and phone, the delivery address, the assigned partner’s details, and a list of ordered dishes.

```text
OrderDetails
    order_id
    placed_at
    delivery_address
    status

    customer_id
    customer_name
    customer_phone

    restaurant_id
    restaurant_name
    restaurant_phone

    delivery_partner_id
    delivery_partner_name
    delivery_partner_phone

    ordered_dishes[]
        menu_item_id
        menu_item_name
        current_price
        is_available
        quantity
        unit_price_at_order
```

This follows the lecture notes’ `OrderDetails` example and uses the attributes in our smaller business brief. Payments and coupons are outside the exercise. The two price attributes have explicit meanings:

- `current_price` is the menu item’s current selling price.
- `unit_price_at_order` is the agreed price per portion on a particular order.

For the worked example, we will inspect a snapshot after Campus Kitchen raises the roll price to ₹140. In this snapshot, Ananya’s earlier order still shows ₹120 per roll.

| Order | Customer | Restaurant | Ordered dishes |
|---|---|---|---|
| 101 | Ananya | Campus Kitchen | Paneer roll × 2 at ₹120 each, lime soda × 1 at ₹60 |
| 102 | Kabir | Campus Kitchen | Paneer roll × 1 at ₹140 |

The prototype groups a variable number of dish selections inside one field. It also copies customer, restaurant, and partner facts into order records. Those choices raise two separate issues. First, QuickBite needs to treat each dish selection as an individual relational record. Second, repeating descriptive facts across records can cause anomalies.

### 5.2 First Normal Form (1NF) — Give each dish selection its own row

For this exercise, a relation is in **First Normal Form** when every attribute position holds a single value from its domain and the relation has no repeating group of fields. In `OrderDetails`, `ordered_dishes[]` contains multiple selections, each with its own item ID, quantity, and price. QuickBite needs to query those selections individually and enforce a reference for each menu item.

To put the prototype into 1NF:

1. Remove `ordered_dishes[]` as a list-valued field.
2. Represent each distinct dish on an order as its own row.
3. Give each dish fact its own column.
4. During this intermediate stage, repeat the order-level facts on each of that order’s rows.

The resulting relation has **one row per distinct dish per order**. The table below shows a subset of its columns.

| `order_id` | `customer_id` | `restaurant_id` | `menu_item_id` | `menu_item_name` | `current_price` | `quantity` | `unit_price_at_order` |
|---:|---:|---:|---:|---|---:|---:|---:|
| 101 | 42 | 7 | 18 | Paneer roll | ₹140 | 2 | ₹120 |
| 101 | 42 | 7 | 19 | Lime soda | ₹60 | 1 | ₹60 |
| 102 | 43 | 7 | 18 | Paneer roll | ₹140 | 1 | ₹140 |

Order `101` has two rows because it contains two distinct items. Its two portions of paneer roll appear together in one row with `quantity = 2`. The subtotal can now be calculated by reading individual quantities and prices.

#### What 1NF fixes and what we still need to inspect

We can now find or refer to each selection individually. The order-level facts still repeat across lines, and the current price for menu item `18` appears in every row containing that item.

This leads to three common **data anomalies**:

| Anomaly | Meaning | QuickBite example |
|---|---|---|
| **Update anomaly** | One logical change requires several copies of a fact to be updated consistently. | Changing Campus Kitchen’s current phone number would require updating every flat row that contains it. |
| **Insertion anomaly** | An independent fact cannot be recorded at its natural level without creating unrelated data. | With order lines as the only row type, QuickBite has nowhere to record a new menu item before someone orders it. |
| **Deletion anomaly** | Removing one fact also removes the only stored copy of an unrelated fact. | If the only line ever containing lime soda were removed, the flat table would also lose its menu information. |

To avoid these problems, we need to know exactly **which attributes determine which facts**.

### 5.3 Functional dependencies — Identify what determines each fact

A **functional dependency**, written `X → Y`, means that whenever two valid rows agree on all attributes in `X`, they must also agree on all attributes in `Y`. `X` is the **determinant**. Both `X` and `Y` may contain one or more attributes.

For example:

```text
customer_id → customer_name, customer_phone
```

If a customer appears on several order lines, all those lines must agree on that customer’s current name and phone in the same snapshot. The customer identity determines those details. This dependency does not imply that the phone number can never change. When the current number changes, the valid current state has a new value for that customer.

Functional dependencies come from the business rules and the meanings of the attributes. A small sample can reveal a contradiction, but a pattern that happens to hold in a small sample is insufficient to establish a dependency. Suppose each of the two sample customers has placed exactly one order. The sample might appear to support `customer_id → order_id`. The brief allows repeat orders, so that dependency does not hold for QuickBite.

#### Derive the dependencies for `OrderDetails`

The following dependencies describe the facts we need to separate:

| Determinant | Attributes it determines | Reason |
|---|---|---|
| `order_id` | `placed_at`, `delivery_address`, `status`, `customer_id`, `restaurant_id`, `delivery_partner_id` | Each order has one set of header facts and at most one current partner assignment. |
| `customer_id` | `customer_name`, `customer_phone` | These facts describe the customer across orders. |
| `restaurant_id` | `restaurant_name`, `restaurant_phone` | These facts describe the restaurant across orders and menu items. |
| `menu_item_id` | `restaurant_id`, `menu_item_name`, `current_price`, `is_available` | Each item belongs to one restaurant and has its own current menu facts. |
| `delivery_partner_id` | `delivery_partner_name`, `delivery_partner_phone` | When a partner is assigned, their ID determines their contact details. |
| `(order_id, menu_item_id)` | `quantity`, `unit_price_at_order` | The brief allows one line per distinct item on an order. The line holds its own quantity and agreed price. |

In the flat relation, `restaurant_id` appears once because the order’s restaurant and the item’s restaurant must agree on every valid line. In the final schema, both `Orders` and `MenuItem` carry a restaurant reference, because each has an owning restaurant that exists independently of the particular order line. Checkout must enforce the agreement when it links the two.

For an unassigned order, the partner fields are absent. For the hand calculation below, use the assigned-order portion of the flat example, where every partner ID is present and the partner dependency can be read as an ordinary functional dependency. The same order-line key applies to unassigned orders. We will handle their optional partner reference explicitly when reconstructing the report.

#### Two prices, two different determinants

The paneer roll has one current menu price in the snapshot:

```text
menu_item_id → current_price
```

But the *same* paneer roll was sold at ₹120 on order `101` and at ₹140 on order `102`. There is no dependency `menu_item_id → unit_price_at_order`. The order also needs to be known:

```text
(order_id, menu_item_id) → unit_price_at_order
```

The same reasoning applies to quantity. Two orders can contain different quantities of the same dish. One order can contain different quantities of different dishes. The quantity belongs to the full order–item pair.

### 5.4 Attribute closure — Verify the candidate key

The **attribute closure** of a set of attributes `X`, written `X⁺`, is the set of attributes that can be determined from `X` using the functional dependencies.

To compute it:

1. Start with the attributes in `X`.
2. Find a dependency whose entire left-hand side is already in the closure.
3. Add all attributes on its right-hand side.
4. Repeat until no dependency adds a new attribute.

A set is a **superkey** when its closure contains every attribute of the relation. It is a **candidate key** when it is a minimal superkey.

#### Compute `(order_id, menu_item_id)⁺`

| Step | Dependency applied | Attributes added to the closure |
|---|---|---|
| Start | Begin with the proposed key | `order_id`, `menu_item_id` |
| 1 | `order_id →` order header facts | `placed_at`, `delivery_address`, `status`, `customer_id`, `restaurant_id`, `delivery_partner_id` |
| 2 | `menu_item_id →` current menu facts | `menu_item_name`, `current_price`, `is_available`. `restaurant_id` is already present. |
| 3 | `customer_id →` customer details | `customer_name`, `customer_phone` |
| 4 | `restaurant_id →` restaurant details | `restaurant_name`, `restaurant_phone` |
| 5 | `delivery_partner_id →` partner details | `delivery_partner_name`, `delivery_partner_phone` |
| 6 | `(order_id, menu_item_id) →` order-line facts | `quantity`, `unit_price_at_order` |

The closure contains all attributes of the flat relation, so the pair is a **superkey**.

#### Check minimality

- **Try `order_id` alone.** We can derive the order header and follow its references to customer, restaurant, and assigned-partner details. We cannot derive a single `menu_item_id` because an order can contain several items. We also cannot derive a specific line’s quantity or agreed unit price.
- **Try `menu_item_id` alone.** We can derive menu information, including the owning restaurant and its details. We cannot derive `order_id` because the same item can appear on several orders. We cannot determine which quantity or agreed unit price applies.

Neither proper subset is a superkey. Therefore, `(order_id, menu_item_id)` is a **candidate key**. Under our stated dependencies, both IDs must appear in any key because neither can be derived from other attributes. We choose this candidate key as the primary key of the flat 1NF relation.

### 5.5 Second Normal Form (2NF) — Remove partial dependencies

An attribute is **prime** if it belongs to any candidate key. A relation is in **Second Normal Form** if it is in 1NF and no non-prime attribute depends on a proper subset of a candidate key.

A **partial dependency** occurs when only part of a candidate key determines a non-prime attribute. The flat relation has a composite candidate key of `(order_id, menu_item_id)`, but several facts require only one of those IDs:

- `order_id → placed_at, delivery_address, status, customer_id, restaurant_id, delivery_partner_id`
- `menu_item_id → restaurant_id, menu_item_name, current_price, is_available`

Consider `placed_at`. Ananya placed one order at one time. The paneer roll row and lime soda row repeat that time because it is an order-level fact. The `menu_item_id` part of the key adds nothing to determining it. The same pattern holds for the item’s current price in the other direction. We need a menu item ID to know its current price. The order ID adds nothing.

#### Separate order, menu, and order-line facts

```text
OrderHeaderDraft(
    order_id PK,
    placed_at, delivery_address, status,
    customer_id, customer_name, customer_phone,
    restaurant_id, restaurant_name, restaurant_phone,
    delivery_partner_id, delivery_partner_name, delivery_partner_phone
)

MenuItem(
    menu_item_id PK,
    restaurant_id, menu_item_name, current_price, is_available
)

OrderItem(
    order_id PK/FK,
    menu_item_id PK/FK,
    quantity, unit_price_at_order
)
```

`OrderHeaderDraft` is an intermediate table used to expose the remaining 3NF violations. The restaurant’s descriptive facts appear in that draft. `MenuItem` keeps the restaurant ID needed to identify its owner.

| Attribute or group | Before 2NF | After the split |
|---|---|---|
| Order placement time, destination, and status | Repeated on every line of an order | One row per order in `OrderHeaderDraft` |
| Menu item name, current price, and availability | Repeated wherever the item appears | One row per menu item in `MenuItem` |
| Customer, restaurant, and partner details shown with an order | Repeated on every line of the order | Temporarily held with the order header, pending 3NF |
| Ordered quantity and agreed unit price | On the flat order line | On `OrderItem`, identified by the full pair |

At this stage, order `101` has one header row. Menu item `18` has one current price in `MenuItem`. `OrderItem` still has two lines for order `101`. The new order header can still repeat Campus Kitchen’s phone across different orders. To see why, we need to follow the dependencies within that header.

### 5.6 Third Normal Form (3NF) — Follow transitive dependencies

A **transitive dependency** occurs when one attribute set determines another through an intermediate set. Consider these dependencies in `OrderHeaderDraft`:

```text
order_id → customer_id
customer_id → customer_phone
```

Together they imply `order_id → customer_phone`. An order ID gets us to a customer ID, and that customer ID gets us to the customer’s phone. The phone is a fact about the customer.

The formal **Third Normal Form** test is that for every nontrivial functional dependency `X → A`, at least one of the following holds:

1. `X` is a superkey of the relation.
2. `A` is a prime attribute of the relation.

A dependency is **nontrivial** when the attribute on the right is outside the set on the left. In `OrderHeaderDraft`, `customer_id → customer_phone` violates 3NF. A customer ID can appear on many orders, so it is not a superkey of the order header. The phone is not part of a candidate key. The same issue occurs with restaurant and assigned-partner details:

```text
order_id → restaurant_id → restaurant_name, restaurant_phone
order_id → delivery_partner_id → delivery_partner_name, delivery_partner_phone
```

#### Move descriptive facts to the records they describe

| Change | Why |
|---|---|
| Move `customer_name` and `customer_phone` into `Customer`, keyed by `customer_id`. | The customer ID determines those facts. `Orders` keeps the customer reference. |
| Move `restaurant_name` and `restaurant_phone` into `Restaurant`, keyed by `restaurant_id`. | The restaurant ID determines those facts. `Orders` and `MenuItem` retain their own restaurant references. |
| Move `delivery_partner_name` and `delivery_partner_phone` into `DeliveryPartner`, keyed by `delivery_partner_id`. | The partner ID determines those facts. `Orders` retains the optional assignment reference. |
| Keep `delivery_address` in `Orders`. | It is the destination selected for that order. The same customer can supply different addresses on different orders. |
| Keep `current_price` in `MenuItem` and `unit_price_at_order` in `OrderItem`. | The current price depends on the menu item. The agreed price depends on the order–item pair. |

Moving the contact details also gives QuickBite a place to register customers, record restaurants and partners, and maintain menus before any order arrives. In the flat table, those records could only appear once there was an order line to attach them to.

### 5.7 Final normalized schema

The names `name` and `phone` below are local to their tables. For example, the flat relation’s `customer_phone` becomes `Customer.phone`.

| Table | Attributes and keys |
|---|---|
| `Customer` | `customer_id` **PK**, `name`, `phone` |
| `Restaurant` | `restaurant_id` **PK**, `name`, `phone` |
| `MenuItem` | `menu_item_id` **PK**, `restaurant_id` **FK → Restaurant**, `name`, `current_price`, `is_available` |
| `DeliveryPartner` | `delivery_partner_id` **PK**, `name`, `phone` |
| `Orders` | `order_id` **PK**, `customer_id` **FK → Customer**, `restaurant_id` **FK → Restaurant**, `delivery_partner_id` **nullable FK → DeliveryPartner**, `placed_at`, `delivery_address`, `status` |
| `OrderItem` | `order_id` **PK/FK → Orders**, `menu_item_id` **PK/FK → MenuItem**, `quantity`, `unit_price_at_order` |

Check the determinant in each relation:

- In `Customer`, `Restaurant`, and `DeliveryPartner`, the respective ID determines the name and phone.
- In `MenuItem`, the menu item ID determines its restaurant, name, current price, and availability.
- In `Orders`, the order ID determines the order-level facts. The customer, restaurant, and partner references are among those facts.
- In `OrderItem`, the full primary key determines the quantity and agreed unit price.

Under the functional dependencies derived in this exercise, the nontrivial determinants in the final tables are keys. That satisfies 3NF. It also satisfies **Boyce–Codd Normal Form (BCNF)** for these stated dependencies, since BCNF requires every determinant in a nontrivial dependency to be a superkey.

Normalization and business-rule enforcement are distinct checks. The normalized schema still needs the rules from Section 4, including a positive quantity, a nonempty order, the same-restaurant condition, availability checks at checkout, and the requirement for a partner in later delivery statuses.

### 5.8 Verify the decomposition

#### Can we reconstruct the order information?

A decomposition is **lossless** if joining the decomposed relations reconstructs the original relation without losing valid rows or introducing combinations that were never present.

The central reconstruction starts with `OrderItem`. Each line joins to exactly one `Orders` row through `order_id` and exactly one `MenuItem` row through `menu_item_id`. Those matches are unique because both referenced IDs are primary keys. The order header then joins to its customer and restaurant. For an optional delivery partner, a **left join** retains the line even before an assignment exists.

```text
OrderItem → Orders → Customer
                   → Restaurant
                   → DeliveryPartner  (optional)

OrderItem → MenuItem
```

The join should match each line by its order and item keys. Joining only on the restaurant ID could pair an order with dishes the customer never selected. `OrderItem` records the actual selected pairs.

For Ananya’s order, reconstruction produces:

| Order | Customer | Restaurant | Dish | Quantity | Agreed unit price | Line subtotal |
|---|---|---|---|---:|---:|---:|
| 101 | Ananya | Campus Kitchen | Paneer roll | 2 | ₹120 | ₹240 |
| 101 | Ananya | Campus Kitchen | Lime soda | 1 | ₹60 | ₹60 |

The subtotal remains **₹300**. The ₹140 current roll price is available from `MenuItem`, and the receipt calculation uses the ₹120 agreed price from Ananya’s `OrderItem` row.

#### Can we enforce the dependencies where the facts are stored?

A decomposition is **dependency-preserving** when the original functional dependencies can be enforced or inferred from dependencies enforced on the individual relations, without reconstructing the entire flat relation.

For example, `customer_id → customer_phone` is enforced by keeping one customer row per `customer_id`. Similarly, `(order_id, menu_item_id) → quantity, unit_price_at_order` is enforced by keeping one order line per pair. The longer implication `order_id → customer_phone` follows from the order having one customer and that customer having one current phone value.

The **same-restaurant rule** has a different role. It compares `Orders.restaurant_id` and `MenuItem.restaurant_id` for an `OrderItem` pair. Each table can satisfy its own functional dependencies while an invalid pair still crosses restaurant boundaries. This rule requires the separate validation identified in Section 4.

### 5.9 Check your understanding

1. **Why can’t `order_id` be the key of the flat 1NF relation?**  
   One order can have several lines. Order `101` appears once for paneer roll and once for lime soda.

2. **What does `(order_id, menu_item_id)⁺` contain, and what does that prove?**  
   It contains every attribute of the flat relation under the stated dependencies. That proves the pair is a superkey. Checking each individual ID proves the pair is minimal and therefore a candidate key.

3. **Why does `order_id → placed_at` violate 2NF in the flat relation?**  
   `placed_at` is a non-prime attribute determined by only one part of the composite candidate key.

4. **Why does `customer_id → customer_phone` violate 3NF in the intermediate order header?**  
   `customer_id` is not a superkey of the header, and `customer_phone` is not prime. Moving the phone to `Customer` puts it in a relation where the determinant is a key.

5. **Why does the agreed unit price stay on `OrderItem`?**  
   Different orders can buy the same item at different prices. The agreed price is determined by the combination of the order and the item.

6. **What changes when the restaurant updates its phone number or the current roll price?**  
   A phone change updates the `Restaurant` row. A current price change updates the `MenuItem` row. Ananya’s delivery address, agreed unit prices, and subtotal remain the facts associated with her order.

### 5.10 Output of this section

We have derived functional dependencies from the business rules, used closure to verify a candidate key, and decomposed the flat `OrderDetails` design through 1NF, 2NF, and 3NF. The resulting six tables preserve the facts QuickBite needs and give each current fact or transaction fact a clear place to live.

The final section will validate the complete schema against the requirements. We will walk through the rows created at checkout, reconstruct the receipt, and test which invalid operations the schema must reject.


## Section 6 — Validate the Final QuickBite Schema

The final step in schema design is to check that the schema supports the workflows and rules in the business requirements document. A primary key can tell us whether a row is uniquely identifiable. A foreign key can tell us whether a reference points to an existing row. Validating the schema asks a broader question: **Can QuickBite record every valid operation, retrieve the information it needs, and reject states the business rules forbid?**

In this section, we will trace Ananya’s order through checkout, assignment, and a menu update. We will then reconstruct her receipt, find orders waiting for a partner, and test invalid operations.

### 6.1 Final schema at a glance

| Table | What one row represents | Attributes and keys |
|---|---|---|
| `Customer` | One registered customer | `customer_id` **PK**, `name`, `phone` |
| `Restaurant` | One restaurant | `restaurant_id` **PK**, `name`, `phone` |
| `MenuItem` | One dish listed by one restaurant | `menu_item_id` **PK**, `restaurant_id` **FK → Restaurant**, `name`, `current_price`, `is_available` |
| `DeliveryPartner` | One delivery partner | `delivery_partner_id` **PK**, `name`, `phone` |
| `Orders` | One order placed by one customer with one restaurant | `order_id` **PK**, `customer_id` **FK → Customer**, `restaurant_id` **FK → Restaurant**, `delivery_partner_id` **nullable FK → DeliveryPartner**, `placed_at`, `delivery_address`, `status` |
| `OrderItem` | One distinct menu item selected on one order | `order_id` **PK/FK → Orders**, `menu_item_id` **PK/FK → MenuItem**, `quantity`, `unit_price_at_order` |

The primary key of `OrderItem` is the **pair** `(order_id, menu_item_id)`. Each component is also a foreign key. All foreign key columns shown are required except `Orders.delivery_partner_id`.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDERS : places
    RESTAURANT ||--o{ MENU_ITEM : lists
    RESTAURANT ||--o{ ORDERS : receives
    DELIVERY_PARTNER o|--o{ ORDERS : handles
    ORDERS ||--|{ ORDER_ITEM : contains
    MENU_ITEM ||--o{ ORDER_ITEM : appears_in
```

The diagram shows that every placed order has at least one line and that an order may have zero or one partner. A separate rule requires a partner when the order reaches either delivery status.

### 6.2 Walk through a valid checkout

Ananya is customer `42`. Campus Kitchen is restaurant `7`. Before checkout, its menu contains these rows:

| `menu_item_id` | `restaurant_id` | `name` | `current_price` | `is_available` |
|---:|---:|---|---:|---|
| 18 | 7 | Paneer roll | ₹120 | Yes |
| 19 | 7 | Lime soda | ₹60 | Yes |

Ananya orders two paneer rolls and one lime soda and supplies her hostel address. QuickBite checks that the request has at least one dish, that each quantity is a positive whole number, and that both dishes belong to Campus Kitchen and are available. It records the agreed unit prices at checkout.

**New row in `Orders`**

| `order_id` | `customer_id` | `restaurant_id` | `delivery_partner_id` | `placed_at` | `delivery_address` | `status` |
|---:|---:|---:|---|---|---|---|
| 101 | 42 | 7 | `NULL` | Time of checkout | Ananya’s hostel address | Placed |

**New rows in `OrderItem`**

| `order_id` | `menu_item_id` | `quantity` | `unit_price_at_order` |
|---:|---:|---:|---:|
| 101 | 18 | 2 | ₹120 |
| 101 | 19 | 1 | ₹60 |

These three rows form **one checkout outcome**. QuickBite should create the order header and all its lines in a single **transaction**, a unit of work whose changes are committed together or rolled back together. If the soda line fails to save, committing only the header and roll line would record an order different from the one Ananya placed. If every line fails, committing only the header would also violate the minimum of one dish.

The checkout must validate the menu facts it relies on as part of accepting the order. If a price or availability change occurs at the same time, the system needs to resolve which menu state applies before it commits the order and records the agreed prices.

### 6.3 Trace changes after checkout

Now apply the later operations from the brief. For each one, identify the exact row and attribute that changes.

| Event | Change in the database | Result for order `101` |
|---|---|---|
| QuickBite assigns Ravi, partner `9`. | Set `Orders.delivery_partner_id` to `9` on order `101`. | The order now has an assigned partner and can still be **Placed**. |
| The order goes out for delivery. | Set `Orders.status` to **Out for delivery** on order `101` after checking that a partner is present. | The order shows the new current status. |
| Campus Kitchen raises the paneer roll price to ₹140. | Set `MenuItem.current_price` to ₹140 on menu item `18`. | The line `(101, 18)` still records the agreed price of ₹120. |
| Campus Kitchen marks lime soda unavailable. | Set `MenuItem.is_available` to false on menu item `19`. | The soda remains on order `101`. A subsequent checkout cannot select it while it is unavailable. |
| Ananya enters a different address on a later order. | Create a new `Orders` row with the address supplied at that checkout. | Support still sees the hostel address on order `101`. |

This exercise tests whether the schema places each fact at the right level. A menu update targets one menu item. A status or assignment update targets one order. The agreed price is recorded on one order line.

### 6.4 Reconstruct the information support needs

A **join** combines rows using a condition that matches related values. To reconstruct order `101`, start with its order header and follow the foreign keys.

| Support needs to see | Where it comes from |
|---|---|
| Order identifier, time, destination, and status | `Orders` |
| Customer name | `Customer`, via `Orders.customer_id` |
| Restaurant name | `Restaurant`, via `Orders.restaurant_id` |
| Assigned partner, if present | `DeliveryPartner`, via `Orders.delivery_partner_id` |
| The selected dishes and quantities | `OrderItem`, via `OrderItem.order_id`, with each name read from `MenuItem` |
| The agreed unit price and line subtotal | `OrderItem.unit_price_at_order`, multiplied by `OrderItem.quantity` |

A **left join** to `DeliveryPartner` preserves the order even when it has no assigned partner. An inner join to that table would require a matching partner row, causing a valid unassigned order to disappear from the result.

#### Example query — View the order lines

```sql
SELECT
    o.order_id,
    o.placed_at,
    o.delivery_address,
    o.status,
    c.name AS customer_name,
    r.name AS restaurant_name,
    dp.name AS delivery_partner_name,
    mi.name AS menu_item_name,
    oi.quantity,
    oi.unit_price_at_order,
    oi.quantity * oi.unit_price_at_order AS line_subtotal
FROM Orders AS o
JOIN Customer AS c
    ON c.customer_id = o.customer_id
JOIN Restaurant AS r
    ON r.restaurant_id = o.restaurant_id
JOIN OrderItem AS oi
    ON oi.order_id = o.order_id
JOIN MenuItem AS mi
    ON mi.menu_item_id = oi.menu_item_id
LEFT JOIN DeliveryPartner AS dp
    ON dp.delivery_partner_id = o.delivery_partner_id
WHERE o.order_id = 101;
```

The result has **one row per distinct dish on the order**, so Ananya’s order produces two rows. Header information such as the destination and status can appear on both result rows for display. The underlying database stores that header information once on `Orders`.

The query does not filter the menu by current availability. Doing so would hide the lime soda from the receipt after Campus Kitchen marks it unavailable. Availability is relevant to accepting a new order, while the order line records a dish accepted at an earlier checkout.

#### Example query — Calculate the order subtotal

```sql
SELECT
    order_id,
    SUM(quantity * unit_price_at_order) AS order_subtotal
FROM OrderItem
WHERE order_id = 101
GROUP BY order_id;
```

| Dish | Calculation | Line subtotal |
|---|---|---:|
| Paneer roll | 2 × ₹120 | ₹240 |
| Lime soda | 1 × ₹60 | ₹60 |
| **Order subtotal** | **₹240 + ₹60** | **₹300** |

The calculation uses the prices agreed at checkout. Campus Kitchen’s later price of ₹140 is available in `MenuItem` and has no effect on this subtotal.

#### Example query — Find orders waiting for a partner

```sql
SELECT order_id, placed_at, delivery_address
FROM Orders
WHERE delivery_partner_id IS NULL;
```

`NULL` represents the absence of an assignment. SQL uses `IS NULL` to test for that condition. Under the brief’s status rule, any order returned by this query must still be **Placed**, since both later statuses require an assigned partner.

### 6.5 Test cases that should fail

A schema can handle the happy path and still permit invalid states. Use the following cases to check both the data model and the operations that write to it.

| Attempt | Why it is invalid | Where to enforce the rule |
|---|---|---|
| Place order `101` for a customer ID absent from `Customer`. | An order must belong to an existing customer. | Required `Orders.customer_id` and its foreign key. |
| Create an order line pointing to a menu item ID absent from `MenuItem`. | Each line must identify an existing menu item. | `OrderItem.menu_item_id` foreign key. |
| Insert `(101, 18)` twice as two lines. | One distinct dish appears once per order. | Composite primary key on `(order_id, menu_item_id)`. |
| Record zero, negative, or fractional portions. | A line represents a positive whole number of portions. | A whole-number data type and a positive-quantity check. |
| Commit a placed order with no order lines. | A placed order must contain at least one dish. | Validate the complete checkout before committing the order and its lines. |
| Add an existing dish owned by another restaurant. | All dishes in one order must belong to the order’s restaurant. | Compare the order’s `restaurant_id` with each selected item’s `restaurant_id` at checkout. |
| Place a new order for a dish that is unavailable. | Every selected dish must be available at checkout. | Check menu availability when accepting the order. |
| Assign a partner ID absent from `DeliveryPartner`. | An assignment must identify an existing partner. | Foreign key on `Orders.delivery_partner_id`. |
| Mark an order **Delivered** while its partner ID is `NULL`. | Later delivery statuses require a partner. | Row-level check on the combination of `status` and `delivery_partner_id`. |
| Store a status outside the three supported states. | The brief uses **Placed**, **Out for delivery**, and **Delivered**. | Restrict the values allowed in `Orders.status`. |

The cross-restaurant case is especially important. Both foreign keys on an order line can pass while the pair is invalid. One key checks that the order exists, and the other checks that the dish exists. The checkout also has to check whether that dish belongs to the restaurant for that particular order.

The status rule illustrates a different pattern. It can be checked using only values on one `Orders` row. A database can enforce that combination wherever the row is written. Workflow checks such as menu availability at purchase time and the minimum number of order lines must be enforced by the write operation or by database logic that can evaluate the relevant rows together.

### 6.6 Check every support requirement against the schema

| Business question | How the schema answers it |
|---|---|
| **What did the customer order, and in what quantities?** | Find the order’s `OrderItem` rows, join to `MenuItem` for names, and read `quantity` from each line. |
| **What unit prices did the customer agree to pay?** | Read `OrderItem.unit_price_at_order` for each line. |
| **Where was the order supposed to go?** | Read `Orders.delivery_address` for that order. |
| **Who was assigned to deliver the order?** | Follow `Orders.delivery_partner_id` to `DeliveryPartner` when an assignment exists. |
| **Which orders are waiting for a partner?** | Find `Orders` rows with `delivery_partner_id IS NULL`. |
| **What was the order subtotal?** | Sum `quantity × unit_price_at_order` across that order’s lines. |

These checks also define the limits of the answer. For example, support can see the order’s **current** status and **current** assignment. The launch brief asks for those facts and places status and assignment history outside the scope.

### 6.7 A repeatable process for designing a schema from a brief

| Step | What to do | What you should have before moving on |
|---|---|---|
| 1. Read the requirements | Identify actors, actions, facts, and rules. Mark phrases such as “at least one,” “later,” and “only after.” | An annotated business brief. |
| 2. List operations | Trace what each action reads, creates, changes, or retrieves. | An operation-to-data map. |
| 3. Group the facts | Separate facts by what they describe. Distinguish current, historical, and derived values. | Candidate entities and attributes. |
| 4. Define the row and its identity | Write “one row represents…” and identify how that row is uniquely distinguished. | Draft tables, attributes, and primary keys. |
| 5. Model relationships | Read every relationship in both directions. Record its minimum and maximum participation. | ER diagram, foreign keys, and optionality. |
| 6. Normalize the design | Derive functional dependencies. Use closure to check candidate keys, and test for repeating groups, partial dependencies, and transitive dependencies. | Relations whose facts sit with the keys that determine them. |
| 7. Validate against the brief | Run a valid workflow, reconstruct the required output, and test invalid operations. | A schema you can explain and verify against the business rules. |

To apply this process independently, start with a single realistic transaction and carry it through every step. Each time you add a column, table, or constraint, tie it back to a named operation or sentence in the brief. Each time you split a table, explain which dependency motivates the split and how the required information can be retrieved afterward.

### 6.8 Final self-check

Try answering these before looking at the expected answers.

1. **What rows does QuickBite create for Ananya’s checkout?**  
   One `Orders` row and two `OrderItem` rows. The two portions of paneer roll are recorded as quantity `2` on one line.

2. **Which fields change when QuickBite assigns Ravi and later sends the order out for delivery?**  
   Assignment sets `Orders.delivery_partner_id`. The later status update sets `Orders.status` to **Out for delivery**.

3. **How can an item become unavailable without disappearing from old receipts?**  
   Its `MenuItem` row is retained and its current availability changes. The earlier `OrderItem` still refers to the same row.

4. **Why can two valid foreign keys still produce an invalid order line?**  
   They can reference an existing order and an existing dish owned by a different restaurant. The relationship between their restaurant IDs has to be checked as well.

5. **Why does Ananya’s subtotal stay ₹300 after the roll price increases?**  
   The receipt uses the agreed unit price of ₹120 from her order line. The price increase changes only the menu item’s current price.

The final schema consists of **`Customer`, `Restaurant`, `MenuItem`, `DeliveryPartner`, `Orders`, and `OrderItem`**. You can verify it by explaining where each fact lives, which key identifies it, how support retrieves it, and which rule prevents invalid data from being recorded.

