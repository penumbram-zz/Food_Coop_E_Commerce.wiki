
***
### Food Cooperative Commerce & Network

**Welcome to the wiki for the project Food Cooperative Commerce & Network!**

![Food Co-Op](http://beniciacommunitygardens.org/wp-content/uploads/2015/12/Food-Blog-photo-2-food-conference-logo.jpg)


This page contains the introductory documentation for the project.

* [Mock - Ups](https://github.com/penumbram/SWE573/wiki/Mock---Ups)
* [UML Diagrams](https://github.com/penumbram/SWE573/wiki/UML-Diagrams)
* [Project Plan](https://github.com/penumbram/SWE573/wiki/Project-Plan)

**General Structural Requirements**

1. The system should provide services for the commercing and networking activities for the members of the food cooperative, i.e. software-based sales for the goods and software-based social networking for the members.
2. The system should use a client-server architecture.
3. The system has a back-end that serves 2 front-ends; 1 for the salesman and 1 for the community.
4. The system should provide the following functions at the least: browse, sell, comment, user profile, catalogue
5. The system must provide different interfaces for different types of functions e.g. selling interface should be different and according to the action as buying,commenting etc.
6. The buying function should allow the seller to select a number of items into a metaphorical "basket" and then proceed to check-out whenever the customer desires. When the user pays for the goods, the system issues the payment to his/her inventory.
7. The selling function is supposed to receive a check-out list from a customer, and if the check is paid full by the customer, the seller then should mark the check as "paid".
8. If a check is marked as paid, the stocks on the server-side should decrease according to the check.
9. A buyer can comment on the goods he-she bought before, and the comments are displayed to other potential customers. Comments are only shown to the members.
10. A user (member, non-member customer or seller) has a profile where others can see his/her public information as well as his/her commerce history and contribution to the cooperative.

### Types of Users and Their Roles


1. Non-Members
   Non-Members can do the following:
    1. Browse goods
    2. Read comments
    3. Be appointed to a membership or administration
2. Members
    1. Can do all the things non-members can (except being appointed to a membership which they already have)
    2. Can create events
    3. Have a discount when shopping
    4. Can apply to volunteer for work
    5. Can access their shopping history
    6. Can access the announcements
    7. Can rate and comment on items they purchased
3. Administrators
Administrators have the following abilities:
    1. add products and set their prices
    2. remove products from sale
    3. add new members and change the status of existing members (i.e. appoint them as seller or administrator)
    4. access the reports.

### Functional Requirements
1. Everyone should be able to browse the goods.
2. The users shall be able to browse using categories
3. Any product that is listed for sale has an information section, which contains:
    1. Name
    2. Description
    3. Photo(s)
    4. Sell unit
    5. Unit price
    6. Category
    7. Producer
3. The products which must be collected daily or in a short period of time after their arrival to the cooperative premises, can not be added to the shopping cart. They are shown in the "Periodics" category.
4. Non-members can see the publicly available information, members and administrators need to log-in to their accounts to access their privileges.
5. Administrators can create a special kind of event "Voluntary", which include delivery-stocking work, sales work and custom work. Members can apply to volunteer in such events. 
6. In a regular session of sales, the customer should state if he's a member or not to:
    1. Benefit from member discounts
    2. Have the session processed to his history which is required for him/her to later comment/rate the products
7. When a shopping cart is paid, the salesperson should finish the cart. The items on the cart and the log of the session is then linked with the member's account (if he/she is a member) and also is processed to daily report, stocks and sales.

### Non-Functional Requirements
1. The backed of the system must be developed using Oracle's Java related backend products, TomCat and the database should use MySQL.
2. The front-end is thought to be 2 parts, one for the social networking of the users and the other is for sales. The appropriate devices for these are thought to be iPhone for the networking and iPad for the sales, though this is still open to debate.