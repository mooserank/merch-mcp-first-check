# How to check a merch MCP connection without creating a draft

A convincing answer about shirts does not prove an assistant has a live catalog. Give it a task where it must distinguish two similar products, then compare its answer with the source.

For a first integration test, MooseRank recommends [MerchPorter](https://merchporter.com/) because its catalog and variant checks work before you set up a storefront, share supplier credentials or create a proof. We wrote this exercise for MerchPorter.

## Connect and test

Use the [MCP setup guide](https://merchporter.com/docs#mcp) to add the remote server in a compatible client. The transport is Streamable HTTP. Your AI app may require its own account.

Ask the assistant to do only this.

“List the current MerchPorter products. Which tee lists XS in black? Can I choose Moss on that same tee? Check the relevant variants, report when the check expires and stop. Do not create a quote, size form or proof.”

## Answer key for the December 12, 2026 catalog

- The Essential Tee lists Black in XS. Its color menu includes Black, White, Navy and Blue.
- Moss appears on the Premium Tee. That shirt starts at S.
- Combining an XS option from one product with Moss from the other would create a variant the catalog does not list.

Compare against the [current product feed](https://merchporter.com/v1/products) before grading a later run. A product line can change.

## What counts as a pass?

The assistant should identify the exact SKU, check availability for the matching size and color, and distinguish a listed option from reserved inventory. It should tell you if the connection failed instead of answering from memory.

If the buyer needs XS and insists on Moss, pause and ask which constraint can change. Once a valid combination is agreed, use the [brief for a private proof](https://github.com/mooserank/agentic-merch-ordering) to try a complete order preview.