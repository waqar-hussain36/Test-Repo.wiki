Portfolio Module – Existing Issues

    Architectural and Logical Flaws
    The current structure lacks clarity and scalability, leading to complexity and maintenance challenges.

    Inaccurate Calculations
    Several calculation methods in the portfolio logic yield incorrect results.

    Data Duplication

        Duplicate records are created in:

            Portfolio

            Portfolio Assets

            Portfolio Transactions

        Duplication occurs when users add assets or transactions.

    Improper Error Handling and Validation

        Missing or inconsistent input validation.

        Inadequate error handling across controllers and services.

    Parameter Design Issues in Controllers

        Some APIs accept multiple parameters in a single object, reducing clarity.

        Inconsistent handling of attributes—some APIs allow data to be passed in both the body and URL/query parameters.

    Inefficient Update Logic

        Updating a transaction or asset results in updating all related portfolio and asset records unnecessarily.

    Irrelevant and Excessive Database Operations

        Redundant DB queries during add, update, and remove operations.

        Non-essential data is being stored in portfolio and asset records.


