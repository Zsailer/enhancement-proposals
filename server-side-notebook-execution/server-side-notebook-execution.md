---
title: Server-Side Document Execution API
authors:
  - name: David Brochart
    github: davidbrochart
  - name: Zach Sailer
    github: zsailer
  - name: Michał Krassowski
    github: krassowski
  - name: Jarrod Millman
    github: jarrodmillman
issue-number: 157
pr-number: 158
date-started: 2026-11-17
---

# Server-Side Document Execution API

## Summary

This JEP proposes a common HTTP API, hosted on the Jupyter server, for running the cells of a document such as a notebook. A client names a document, a kernel, and the cells to run. The server queues the cells, sends them to the kernel, and writes the results into the shared notebook document. Clients see the results through document synchronization, the same way they see any other edit.

## Motivation

In Jupyter today, the browser tab that ran a cell is also the one that collects the kernel's output and writes it into the notebook. If that tab closes, the computer goes to sleep, or the network drops, the kernel keeps running but its output has nowhere to go. Long-running work, such as model training or large data queries, is especially exposed, because users are likely to disconnect before it finishes. The request to restore output after a disconnect has been open since 2015 ([notebook#641](https://github.com/jupyter/notebook/issues/641)), and people mostly work around it by writing logs to files or moving the job out of the notebook.

Shared notebooks have the same problem. Collaborators see results only while the person who ran the cell stays connected. When that person leaves, everyone else is left looking at a cell that never finishes.

It also means that only a browser can run a cell. AI agents and scripts have no standard way to work in an open notebook, so each tool builds its own side channel, and users don't see that work appear in the notebook in front of them.

This JEP moves that job to the server. A client asks the server to run specific cells, and the server writes the outputs into the shared notebook as they arrive. Users can start a run, close their browser, and find the results when they return. Collaborators can watch outputs arrive even if they didn't start the run, and agents can run cells in a notebook that users have open.

Jupyverse, jupyter-server-documents, and jupyter-server-nbmodel have each explored server-side execution, and each has contributed valuable experience to the design. Each arrived at its own API, so a frontend must currently be written against one server at a time. A shared API builds on this work and lets users get the same behavior from any frontend on any server that implements it.

## Guide-level explanation

When a user runs one or more cells, the frontend sends the ID and source hash of each cell to the server in a single request. The hashes represent the cell source the user saw when they requested execution. If another collaborator's edit has already reached the server and changed any requested cell, the server rejects the entire request. The frontend can synchronize the document and let the user decide whether to run the updated cells.

An HTTP `200` means the batch has been queued. As the kernel executes the cells, the server writes outputs, execution counts, and execution states to the shared document. The initiating frontend and other collaborators receive these updates through document synchronization. The response never contains outputs. A client that wants results, whether it was connected the whole time or joins an hour later, gets them by synchronizing the document. A frontend can also link a request to the one before it, so rapid requests enter the queue in the intended order even if they arrive at the server out of order.

## Reference-level explanation

### Endpoint and request

```http
POST /api/kernels/{kernel_id}/execute
```

```json
{
  "document_id": "json:notebook:<file_id>",
  "cells": [
    {
      "cell_id": "cell-1",
      "source_hash": "123456789"
    },
    {
      "cell_id": "cell-2",
      "source_hash": "987654321"
    }
  ],
  "request_id": "6f1c0a52-3d1e-4b7a-9a0e-2f4c8e1b7d10",
  "previous_request_id": "0b9d7c34-81a2-4f56-b3c9-5e6a1d2f8c47",
  "options": {
    "stop_on_error": true,
    "record_timing": false
  }
}
```

- `document_id` identifies the document to run cells in. Notebooks are the supported document type in this JEP. The server resolves `kernel_id` from the URL and verifies that the document is attached to that kernel.
- `cells` lists the cells in the order they should be enqueued. Each entry identifies a code cell and includes its required `source_hash`. Cells that do not exist, or that are not code cells, make the request invalid. Compute the hash using MurmurHash2 with seed 0 over the UTF-8 encoding of the cell source and send it as a decimal string. The example uses illustrative hashes.
- `request_id` is required. It is an opaque identifier, such as a UUID, that is unique within the document. The server uses it to link requests and for logging and tracing.
- `options` is optional. It carries per-request execution settings. The keys shown here are examples and not a final set. The `jupyter/schema` repository will hold the full definition. `stop_on_error` defaults to `true`.
- `previous_request_id` is optional. It names an earlier request that this request must be enqueued after. See [Request ordering](#request-ordering).

### Validation and enqueueing

1. Resolve the notebook document. If the request names a `previous_request_id` that has not been enqueued yet, wait for it.
2. Resolve the requested cells and validate every source hash against the server's document state.
3. If validation fails, reject the whole batch without enqueueing any cells.
4. Enqueue all cells as a single batch, preserving their order, and return `200` once they are enqueued.
5. Execute the cells through the associated kernel and write their outputs, execution counts, and execution states to the shared notebook. Clients receive those changes through document synchronization.

### Execution semantics

- Requests are fire-and-forget. The response reports only whether the batch was accepted.
- Each cell has an execution state of `idle`, `running`, or `queued`. When a batch is enqueued, the server sets its cells to `queued` and clears their previous outputs. A cell becomes `running` when the kernel starts executing it and returns to `idle` when it finishes.
- The server records the cell source that passed hash validation when it enqueues the cell, and the kernel executes that source. If the cell is edited while it waits, the edit is not rejected and does not change what runs.
- Cells in a notebook execute one at a time, in the order they were enqueued, across all clients. A later batch waits for earlier cells to finish.
- If a cell raises an error and `stop_on_error` is `true`, the remaining cells in the same request are not executed. The server returns them to `idle` and clears their outputs and execution counts, as JupyterLab does. Cells from other requests are not affected. The error appears as an output of the failing cell. If `stop_on_error` is `false`, the remaining cells run.
- Outputs are written to the document as the kernel produces them, and the execution count and `idle` state are written together when a cell finishes.

### Request ordering

HTTP requests can arrive at the server in a different order than the client sent them. A client that depends on order, such as one sending "Run All" in several batches, sets `previous_request_id` to the `request_id` of the request that must come first.

- The server enqueues a request only after the request it names has been enqueued. For example, if request `B` names request `A` and arrives first, it waits until `A` has been enqueued. The server can accept `B` while cells from `A` are still executing.
- If the named request is rejected, or does not arrive before the ordering timeout, the server rejects the waiting request with `409` and the matching reason. The timeout is configurable and defaults to 10 seconds. A kernel disconnect releases waiting requests in the same way as a rejection.
- A request without `previous_request_id` is enqueued as soon as it is validated.
- After a failed request, the client should let the user rerun the affected cells, and can start a new chain of requests.

### Authorization

The endpoint requires an authenticated user. The server authorizes the `execute` action on the `kernels` resource, the same check used for the kernel WebSocket. Attribution of who ran a cell, and the trust level of outputs written on behalf of agents, are left to the authorization layer and are not specified here.

### Responses

| Status | Meaning | Response body |
| --- | --- | --- |
| `200` | Request accepted and cells enqueued | |
| `400` | Invalid request, including a missing or duplicate `request_id`, an unknown document, or an unknown or non-code cell | |
| `404` | The kernel in the URL does not exist | |
| `409` | The document is attached to a different kernel | `{"error":"kernel_mismatch"}` |
| `409` | A cell's source hash differs | `{"error":"source_mismatch","cell_id":"…"}` |
| `409` | The request named by `previous_request_id` was rejected, or the kernel disconnected while waiting | `{"error":"previous_request_unavailable","reason":"rejected"}` |
| `409` | The request named by `previous_request_id` did not arrive before the ordering timeout | `{"error":"previous_request_unavailable","reason":"timeout"}` |

### Relationship to existing Jupyter protocols

Kernels continue to receive standard execution requests and produce standard kernel messages. Existing client-driven execution remains supported. With the HTTP endpoint, the server consumes the kernel's execution results and applies them to the shared notebook document.

## Rationale and alternatives

Server-side execution lets a batch continue independently of the initiating client's connection. Reusing document synchronization gives collaborators a common view of execution results without requiring a second channel for those results.

Keeping execution orchestration entirely in the frontend preserves the existing kernel WebSocket workflow but ties output handling to that client.

[Jupyverse](https://github.com/jupyter-server/jupyverse), [jupyter-server-documents](https://github.com/jupyter-ai-contrib/jupyter-server-documents), and [jupyter-server-nbmodel](https://github.com/datalayer/jupyter-server-nbmodel) already implement server-side notebook execution. In the absence of a shared specification, each project has defined its own API, so frontends must account for implementation-specific differences. Standardizing the request format and execution behavior gives frontends a common API across servers.

## Prior art

[Jupyverse PR #191](https://github.com/jupyter-server/jupyverse/pull/191) first introduced HTTP-triggered cell execution with results propagated through the shared notebook document. [jupyter-server-documents](https://github.com/jupyter-ai-contrib/jupyter-server-documents) and [jupyter-server-nbmodel](https://github.com/datalayer/jupyter-server-nbmodel) built on that approach.

[jupyter-server-documents PR #248](https://github.com/jupyter-ai-contrib/jupyter-server-documents/pull/248) established the starting API and addressed source consistency, ordering, batch execution, and collaboration. [PR #323](https://github.com/jupyter-ai-contrib/jupyter-server-documents/pull/323) updated request ordering to use a per-client sequence counter. This JEP replaces the counter with an explicit link to the previous request, which avoids a rejected request leaving later requests waiting for a sequence number that never gets used.

## Unresolved questions

- How should the server route kernel stdin requests (`input_request`) to a frontend and relay its `input_reply`? What should happen if no frontend is connected or several collaborators can reply?
- What state should a queued cell end in when it cannot run, for example because the kernel disconnects or does not become ready, and should the client be told why?
- How should a kernel interrupt or restart affect cells that are still queued?
- How should the server apply updates to existing outputs in the shared notebook, such as `update_display_data` messages targeting a `display_id`? Storing these updates may have security implications (see [GHSA-2v7v-5fcf-3c6m](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-2v7v-5fcf-3c6m)).
- How should the server handle race conditions for widgets? See [ipywidgets#4026](https://github.com/jupyter-widgets/ipywidgets/issues/4026) and [jupyter-server-documents#297](https://github.com/jupyter-ai-contrib/jupyter-server-documents/issues/297#issuecomment-5225935809).
- How long should the server remember completed `request_id` values, so that `previous_request_id` can be resolved and duplicates detected?

## Reference implementation

The first implementation will live in [jupyter-collaboration](https://github.com/jupyterlab/jupyter-collaboration), where document synchronization is built on CRDTs today. A shared [conformance suite](https://github.com/Zsailer/jupyter-server-side-documents-conformance) checks that implementations follow the API. Once the API is stable and reliable, it will become a default extension of `jupyter-server`, so that installing `jupyter-server` is enough to get the Server-Side Document Execution API.

## Future possibilities

The HTTP endpoint could eventually become the sole API for notebook execution. Before retiring WebSocket-based notebook execution, the server-side API would need to support workflows that rely on it today, including interactive stdin and updates to existing outputs. Servers and frontends would need to adopt the API, and clients would need a deprecation period to migrate.

Removing the kernel WebSocket endpoint entirely would also require a migration path for its other uses, including non-notebook clients and Jupyter widgets. Widgets use Comm messages over the kernel WebSocket to exchange state updates and interaction events between the frontend and the kernel. A replacement transport would need to preserve that bidirectional communication for as long as widgets remain active. One possible approach is to use conflict-free replicated data types (CRDTs) to synchronize widget state between the kernel and frontends, as demonstrated by [ypywidgets](https://github.com/QuantStack/ypywidgets).

### Clients without document synchronization

Scripts and other simple clients may not be able to take part in document synchronization, so they have no direct way to read cell results. A future extension could publish execution state changes as events, for example through `jupyter-events`, keyed by `request_id`. Pre- and post-execution events could support notifications as well. This JEP leaves that out of scope.

### Other document types

`document_id` is not specific to notebooks. Consoles could be supported later, which would let users expect the same behavior in every place they run cells. The same applies to executing Markdown cells, for example in the style of `jupyterlab-myst`.

### Cancelling queued cells

JupyterLab can only interrupt a kernel, which cancels the running cell and every cell queued behind it. A separate endpoint could cancel the queued cells of a single request.
