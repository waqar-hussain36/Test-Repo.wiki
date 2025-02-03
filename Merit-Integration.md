
# ETA for Merit Integration & Dynamic Module Restructuring    

Since we have already integrated Reloadly into our system, we are now planning to integrate Merit. To ensure smooth scalability and maintainability, we will create a separate, dynamic module capable of efficiently handling both services. This approach will simplify the management of current integrations and support future ones without significant structural changes.     


## Integration of the Merit APIs:    

1. **Explore Merit Documentation and Test Merit APIs by Placing an Order:** 4 hours(Day 1)
* Review Merit’s API documentation thoroughly.
* Test Merit APIs by simulating the placement of an order to understand the workflow.

2. **Overview of the Existing Reloadly Module and Creation of a New Dynamic Module:** 4 hours(Day 2)
* Analyze the current Reloadly module to identify reusable components and integration points.
* Design and initialize a new dynamic module to accommodate Merit and future integrations.

3. **Database Schema & Cron Jobs for Product Dumping:** 4 hours(day 3)
* Design and implement a database schema to store Merit products.
* Create cron jobs to fetch products from Merit and dump them into the database.

4. **Required Endpoints for Merit Product Orders:** 12 hours(day 4-6)
* **Merit Product Listing Endpoint:** Fetch and display available Merit products.
* **Merit Pre-Order Endpoint:** Allow users to place pre-orders for Merit products.
* **Promo Code Application Endpoint:** Enable users to apply promo codes during the ordering process.
* **Payment Hash Submission Endpoint:** Handle the submission of payment hashes for order validation.
* **Refresh Merit products:** Update merit products by admin

5. **Required Cron Jobs:** 8 hours(Day 7-8)
* **Payment Confirmation Cron Job:** Monitor and confirm payments across all supported chains.
* **Order Placement:** Place the order with Merit after confirming the payment.
* **Order Tracking Cron Job:** Track the status of orders placed with Merit, updating the order status until completion.   

6. **Merge Reloadly module:** 8 hours (Day 9-10)
* Integrate all Reloadly endpoints into the newly created dynamic module, ensuring compatibility with both Merit and Reloadly services.

7. **Testing and Validation:** 4 hours (Day 11)
* Once the module is merged and dynamic, thoroughly test the endpoints for both Merit and Reloadly. Check edge cases, error responses, and ensure that the integration works as expected for both services.

8. **Documentation:** 4 hours (Day 12)
* Update the documentation to explain how the module dynamically works with both Merit and Reloadly. Include examples for each provider.


