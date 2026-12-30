[← Back to Hà’s profile](https://github.com/Hthnhh03)

# SmartBite

**Business analysis** · Academic project

In SmartBite, I translated stakeholder needs into user stories and modelled invoice generation. One short instruction, **“Generate invoice,”** leaves a question open. If a user clicks twice because the first request is slow, should the system issue two invoices?

## A business rule to validate

Suppose the business allows only one active invoice per order. The first check is whether an active invoice already exists.

![Proposed flow. Return the existing invoice if one is active. Otherwise create a new one.](../assets/invoice-flow.svg)

## From requirement to test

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
