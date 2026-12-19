<picture>
  <source media="(max-width: 640px)" srcset="./kya-os-mobile.png">
  <img width="100%" src="./kya-os.png" alt="KYA-OS — Know Your Agent Operating System">
</picture>

# Give agents permissions you can verify.

<table>
  <thead>
    <tr>
      <th align="left" width="440">You asked your agent to…</th>
      <th align="left" width="440">Did you authorize it to…</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Find a flight</td><td><strong>Book it?</strong></td></tr>
    <tr><td>Draft an email</td><td><strong>Send it?</strong></td></tr>
    <tr><td>Review your code</td><td><strong>Merge it?</strong></td></tr>
    <tr><td>Find a meeting time</td><td><strong>Schedule it?</strong></td></tr>
    <tr><td>Compare products</td><td><strong>Purchase one?</strong></td></tr>
    <tr><td>Look up an order</td><td><strong>Issue a refund?</strong></td></tr>
  </tbody>
</table>

### You know what you authorized. How does the service know?

KYA-OS is an open protocol that lets AI agents carry signed proof of their permissions, services independently verify those permissions, and both parties audit what happened afterward.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./flight-check.png">
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="./flight-mobile-mint.gif">
  <source media="(max-width: 640px)" srcset="./flight-mobile-paper.gif">
  <source media="(prefers-color-scheme: dark)" srcset="./flight-mint.gif">
  <img width="100%" src="./flight-paper.gif" alt="You authorize Atlas to book one flight from Boston to New York for up to $500 within 30 minutes. After 12 minutes, the airline checks a $438 booking against your signed approval. Both sides can verify the receipt.">
</picture>

<details>
<summary>Read the flight example</summary>

You give Atlas permission to book one flight from Boston to New York. You sign an approval with a $500 limit and a 30-minute window. The airline checks the request against it before issuing a ticket.

| What the airline checks | Your approval | Atlas’s request |
| --- | --- | --- |
| Action | Book one ticket | Book one ticket |
| Route | Boston to New York | Boston to New York |
| Fare | Up to $500 | $438 |
| Time | Within 30 minutes | 12 minutes later |

In this example, the airline checks its own fare and records that the approval has been used. The signed record lets both sides check what happened afterward.

</details>

<br>

## See it in action

Try both examples in your browser. No installation required.

<table>
  <tr>
    <td width="440" valign="top">
      <strong><a href="https://builders.kya-os.org/#signature">Check an agent’s permissions</a></strong><br>
      Try the Read access and Revoked examples to see what changes.
    </td>
    <td width="440" valign="top">
      <strong><a href="https://builders.kya-os.org/verify/">Verify an audit trail</a></strong><br>
      Load the signed sample, then try the altered copy to see which checks fail.
    </td>
  </tr>
</table>

<br>

## Build something

Already running a TypeScript MCP server? Start signing results without changing your tool handlers.

<table>
  <tr>
    <td width="440" valign="top">
      <strong><a href="https://github.com/decentralized-identity/kya-os-mcp/tree/main/examples/embedded-agent">Run an agent locally</a></strong><br>
      Watch an agent request permission and retry a tool call after approval.
    </td>
    <td width="440" valign="top">
      <strong><a href="https://github.com/decentralized-identity/kya-os-mcp#migrate-any-mcp-server-in-2-lines">Add KYA-OS to your server</a></strong><br>
      Use the TypeScript SDK to sign the results your tools already return.
    </td>
  </tr>
</table>

<details>
<summary>See the two lines that add signed results</summary>

Install <code>@kya-os/mcp</code>. Add the import alongside your other imports and call <code>withKyaOs</code> after creating the server and before connecting it.

```ts
import { withKyaOs, NodeCryptoProvider } from '@kya-os/mcp';
await withKyaOs(server, { crypto: new NodeCryptoProvider() });
```

Your tool can return the same content. The SDK attaches proof in <code>_meta</code>. [Permission checks](https://github.com/decentralized-identity/kya-os-mcp#protect-tools-with-human-consent) and [shared storage](https://github.com/decentralized-identity/kya-os-mcp#multi-instance-deployments) require separate setup.

</details>

<br>

## Get involved

<table>
  <tr>
    <td width="440" valign="top">
      <strong><a href="https://builders.kya-os.org/builders/">Explore the ecosystem</a></strong><br>
      Browse community projects or submit your own for review.
    </td>
    <td width="440" valign="top">
      <strong><a href="https://discord.gg/RD8At45ZPk">Join the conversation</a></strong><br>
      Ask a question on Discord or share what you’re building with KYA-OS.
    </td>
  </tr>
</table>

---

[Specification](https://github.com/decentralized-identity/kya-os-mcp/blob/main/SPEC.md) · [TypeScript SDK](https://github.com/decentralized-identity/kya-os-mcp) · [Schemas](https://schema.kya-os.org/) · [Conformance](https://builders.kya-os.org/conformance/) · [Discord](https://discord.gg/RD8At45ZPk)
