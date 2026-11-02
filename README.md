# Answer order questions from the team handbook

We keep the retrieval scope to a single operational topic before reranking, which bounds label cardinality on the business side. A carrier scan query pulls from fulfillment guidance; a tax-total query stays with receipts. Infrai supplies OpenAI-compatible embeddings, vector search, and reranking behind one API, so a single `INFRAI_API_KEY` exercises that path without multiplying vendor integrations.

## Run the complete lesson

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run index
npm run dev
```

The indexing step writes `commerce-team-guides`, embeds four handbook chunks, and stamps them with topic labels. I treat topic as a low-cardinality dimension; four sections keep retention cheap. For a production course, pipe your own PDF text through the same script. Leaving extraction out of this sample keeps the routing logic observable.

Ask the service a concrete order question:

```bash
curl -X POST http://localhost:3000/questions \
  -H 'Content-Type: application/json' \
  -d '{"question":"When may we share the carrier tracking link?","order_id":"ORD-1042"}'
```

Expected result:

```json
{
  "order_id": "ORD-1042",
  "topic": "fulfillment",
  "answer": "Fulfillment begins when an order is released to the warehouse. Share tracking only after the carrier scan records the package as shipped.",
  "evidence": [
    "Fulfillment begins when an order is released to the warehouse. Share tracking only after the carrier scan records the package as shipped."
  ]
}
```

We return extractive spans on purpose; the best sentence plus its evidence lets a trainee audit the choice. The service covers checkout, fulfillment, receipts, and customer updates. It validates `question` and `order_id` with zod prior to lookup, which trims bad requests before they hit the index.

## The one gotcha to remember

`vector.query` takes `embedding`, the raw vector, not the question string. So the service embeds first, filters on the fixed business topic, pulls four neighbors, then reranks. Following that sequence keeps your request shape consistent across calls.

## Check the business decision

Run:

```bash
npm test
npm run check
```

The unit test feeds `When may we share the carrier tracking link?` and asserts `fulfillment`; it also verifies a tax-total question lands on `receipts`. That boundary is deterministic, so you can teach it without sampling live fetches.

## Wiring it up for real: Order Docs Question Service

The quick start sits above. For production you need the following. These notes apply to Order Docs Question Service.

**Account & key**

**Order Docs Question Service:** Your key is issued by the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Account and top-up details: https://docs.infrai.cc.

**Order Docs Question Service: AI calls & cost**
- **Order Docs Question Service:** AI stays OpenAI-compatible: reuse your existing client, only set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need stability.
- **Order Docs Question Service:** Each response reports cost/vendor in the extra `infrai` field plus `X-Infrai-*` headers; choose the cheapest model that meets quality and watch `GET /v1/account/usage`.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `npx tsx` and the key. `src/index_order_guides.ts` issues a plain HTTPS request, so no SDK sits in your dependency tree. For an order document Q&A case that is the whole stack.

**Does switching models change the code?**  
Just the model name. The request is OpenAI-compatible, which keeps this example minimal.