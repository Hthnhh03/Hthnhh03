[← Back to Hà’s profile](https://github.com/Hthnhh03)

<img align="right" width="24%" src="../assets/smartbite.webp" alt="SmartBite, a business analysis case study">

# SmartBite

*Academic project · Business analysis*

In SmartBite, I translated stakeholder needs into user stories and modelled how the system generates an invoice. One short instruction, **“Generate invoice,”** turns out to hide several decisions.

## Reading the same request three ways

| Model | Question it helps answer |
| --- | --- |
| User story | Who needs the invoice, and what will they do with it? |
| BPMN process | When is the order ready for invoicing, and who handles an exception? |
| UML sequence diagram | Which component retrieves the order, creates the invoice and returns it to the user? |

## A question I’d bring to a review

Imagine someone clicks twice because the first request is slow. Should the second click issue another invoice or retrieve the first one?

If the agreed rule is one active invoice per order, I would write the acceptance example this way.

> **Given** an order already has an active invoice,<br>
> **when** the user requests the invoice again,<br>
> **then** the system returns the existing invoice with the same number.

That example gives a stakeholder a concrete rule to challenge and a tester a result they can check. It also leaves a separate question for the next conversation. Who can reissue a corrected invoice?
