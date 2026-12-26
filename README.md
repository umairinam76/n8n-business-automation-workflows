# n8n business automation workflows

Three importable local exercises. Manual Trigger → synthetic input → routing decision. All nodes use built-in types. The examples have no credentials, webhooks, external writes or schedules. Keep them inactive.

In a new blank workflow, follow [n8n’s import instructions](https://docs.n8n.io/workflows/export-import/), select one JSON file, then execute manually. Inspect the final node. The example nodes are intended for a development workspace. Edit the middle node to exercise another branch.

| File | Expected decisions in order | Before connecting a real system |
| --- | --- | --- |
| [CRM follow-up after a voice call](./crm-follow-up.json) | queue_follow_up, no_outreach, review | Verify consent, suppression status and the authenticated account. |
| [Restaurant ticket exceptions](./restaurant-order.json) | ticket_received, reconcile, transfer_to_staff | Reconcile by order ID before retrying. Never infer allergen safety. |
| [Route a viewing request](./viewing-request.json) | viewing_confirmed, agent_review, ask_listing | Use trusted listing ownership and calendar receipts. |

## Scope

The JavaScript branches were checked against nine synthetic records in Node.js. Run the imports in your n8n version to verify the editor behavior. Before any real writes, validate inputs and use a durable operation ID per tenant. A routing label is not evidence of a completed action.

[Engineering examples by Umair Inam](https://umair-portfolio-brown-one.vercel.app/case-studies?utm_source=github&utm_medium=referral&utm_campaign=n8n)
