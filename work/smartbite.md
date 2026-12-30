[← Back to Hà’s profile](https://github.com/Hthnhh03)

# SmartBite

**Business analysis · Deakin University · 2026**

A demand forecast tells a buyer how much stock they might need. **How much should they actually order?** The answer depends on stock already available and what suppliers have agreed to deliver.

For SmartBite, I designed a proposed procurement workflow connecting demand forecasts, inventory and suppliers. I translated stakeholder needs into prioritised user stories and used BPMN and UML to describe the process and system interactions.

## From a forecast to an order

Here’s a simplified example I use to explain the requirements. Assume one delivery period, no safety stock and no minimum pack size.

| Input | Quantity |
| --- | ---: |
| Forecast demand | 120 units |
| Usable stock on hand | 35 units |
| Confirmed delivery before the cut-off | 50 units |
| **Proposed order** | **35 units** |

If the supplier moves the shipment past the cut-off, the buyer needs **85 units** for this period. That one change raises two questions for the team. Which delivery status counts as confirmed? Who reviews an order when the shipment changes after approval?

> **Proposed acceptance criterion**<br>
> Given the buyer has 35 usable units and needs 120, when the only incoming delivery slips past the cut-off, the draft order should show 85 units and explain why it changed.

The quantities and rule above are illustrative. A production rule would also need to account for pack sizes, reserved stock and the supplier’s lead time.

## What happens after ordering?

I also modelled invoice generation. If a user clicks twice because the first request is slow, should the system issue two invoices?

### A business rule to validate

Suppose the business allows only one active invoice per order. The first check is whether an active invoice already exists.

![Proposed flow. Return the existing invoice if one is active. Otherwise create a new one.](../assets/invoice-flow.svg)

### From requirement to test

| Model | Question it helps answer |
| --- | --- |
| User story | Who needs the invoice, and what will they do with it? |
| BPMN process | When is an order ready for invoicing, and who handles an exception? |
| UML sequence diagram | Which component retrieves the order, creates the invoice and returns it to the user? |

For a repeat request, I’d propose this acceptance criterion.

> **Given** an order already has an active invoice,<br>
> **when** the user requests the invoice again,<br>
> **then** the system returns the same invoice number and creates no additional invoice.

### What if the requests overlap?

If two requests arrive before either has saved an invoice, both could take the “No” branch. I’d test this case separately with the engineering team. After both requests finish, the order should have exactly one active invoice. I’d also confirm what the second user should see while the first request is still in progress.
