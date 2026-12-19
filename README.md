# CloudSnap

CloudSnap is a photo gallery our team built across five services. I co-designed the architecture, helped integrate the services and built the [Node.js and MongoDB service](https://github.com/Me-AU/usage-monitoring-microservice) that tracks each user’s daily bandwidth and handles email alert requests.

I wrote seven offline checks to see what other services could infer from the API responses. Two very different outcomes looked identical to the caller. A successful email handoff and a rejected one both returned **HTTP 200**. The checks also cover the daily reset and invalid transfers.

## What happens when the day changes?

Suppose a user transfers 1,024 bytes and then another 512. The service records **1,536 bytes** for the day. On the first update the next day, a 128-byte transfer starts a fresh total of **128 bytes**. The reset happens on that request, using the server’s local date.

Those three updates send no email. A separate request to `POST /alert/:userId` starts a mail attempt. In an offline test, both a successful handoff and a rejected handoff returned **HTTP 200**. A caller can use that response to acknowledge the request. Delivery needs separate confirmation.

[Reproduce all seven checks offline](https://github.com/Me-AU/usage-monitoring-microservice#verified-behavior) · [Inspect the service revision used here](https://github.com/Me-AU/usage-monitoring-microservice/blob/d7848afa77dd35f9e473ab3b086872813877ba3d/app.js)

## How the team split the work

The list below identifies each service lead. We worked together on the design and integration of the gallery.

![CloudSnap service architecture](images/architecture.jpg)

- [Usage monitoring](https://github.com/Me-AU/usage-monitoring-microservice) — Syed Ahsan Ullah Tanweer
- [Frontend](https://github.com/Mr-H-Mehdi/FrontendMicroServ) — Hussain Mehdi Kazmi
- Controller — Shumail Qaiser. The archived service link is unavailable to signed-out visitors.
- [Storage management](https://github.com/Nida-Naveed/StorageManagementService) — Nida Naveed
- [Account management](https://github.com/NavairaRehman/UserAccMgmtServ) — Navaira Rehman

The [submodule configuration](.gitmodules) lists the component repositories. Running the full gallery requires access to those services and their configuration. For the offline checks, use the current usage-monitoring repository. The gallery’s pinned revision predates the test script.
