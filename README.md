# A reversible marketplace hostname cutover

This example treats a DNS change like a small Next.js release: the request is typed at the boundary, the incumbent remains an explicit target, and the output tells the marketplace what happened to sellers, buyers, and orders. Infrai keeps the DNS calls behind one key and a small REST client, so the code is readable without a vendor SDK.

## The workflow

`src/marketplace_cutover.ts` starts with a request body for `shop.example.com`, one seller asset, and one buyer order. Zod checks the body before any network call. The live path gets the `zone_id` from the domain lookup, lists the zone records, then prints a concrete handoff using a 60-second TTL.

The record payload uses DNS names as the API expects: `CNAME` for the hostname, and `zone_id` as the record key. The client reads the envelope before considering the HTTP status, surfaces a rejected envelope, and gives 429 responses an exponential pause while respecting `Retry-After`.

## Cutover checklist

1. Set `INFRAI_API_KEY` in the shell.
2. Confirm the domain lookup returns the zone used by the hostname.
3. Review the existing records returned by the list call.
4. Keep the incumbent target available while the candidate is checked.
5. Set `candidateReady` to `true` only after the application probe passes.
6. Send the printed buyer updates and seller handoff with the same order identifiers.

When the probe is false, `decideCutover` selects the incumbent target and labels the result `rollback`. That is the rollback path: the decision is data, so a route or job can publish the same state to the marketplace UI.

## Run it locally

Install dependencies, then run the focused decision test:

```sh
npm install
npm test
```

The test input is one seller asset and one buyer order with `candidateReady = false`; the expected result is `rollback`, the incumbent URL, and one buyer update. To exercise the live request boundary, export `INFRAI_API_KEY` and run:

```sh
npm start
```

The command prints the successful cutover decision as JSON. It does not perform a DNS write; the update method is kept on the client for the next route that has a verified record id.

## Setting up for real use: Marketplace DNS Cutover Ttl Cutover Marketplace Typescript M

The code stays simple on purpose — here's what to set up before going live: The details below apply to Marketplace DNS Cutover Ttl Cutover Marketplace Typescript M.

**Account & key**

**Marketplace DNS Cutover Ttl Cutover Marketplace Typescript M:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.
