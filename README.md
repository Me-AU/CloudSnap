# CloudSnap

I co-designed CloudSnap with a team building a photo gallery across five services. We had to decide where to count bandwidth and who would trigger an alert. I built the [usage monitor](https://github.com/Me-AU/usage-monitoring-microservice) in Node.js and Express. It keeps a daily bandwidth total for each user in MongoDB. The caller decides when to request an email alert.

## What happens when the day changes?

Suppose a user transfers 1,024 bytes and then another 512. The service records **1,536 bytes** for the day. On the first update the next day, a 128-byte transfer starts a fresh total of **128 bytes**. The reset happens on that request, using the server’s local date.

Those three updates send no email. A separate request to `POST /alert/:userId` starts a mail attempt. In an offline test, both a successful handoff and a rejected handoff returned **HTTP 200**. A caller can use that response to acknowledge the request. Delivery needs separate confirmation.

[Reproduce all seven checks offline](https://github.com/Me-AU/usage-monitoring-microservice#verified-behavior) · [Inspect the service revision used here](https://github.com/Me-AU/usage-monitoring-microservice/blob/d7848afa77dd35f9e473ab3b086872813877ba3d/app.js)

## How the team split the work

![CloudSnap service architecture](images/architecture.jpg)

- [Usage monitoring](https://github.com/Me-AU/usage-monitoring-microservice) — Syed Ahsan Ullah Tanweer
- [Frontend](https://github.com/Mr-H-Mehdi/FrontendMicroServ) — Hussain Mehdi Kazmi
- Controller — Shumail Qaiser. The archived service link is unavailable to signed-out visitors.
- [Storage management](https://github.com/Nida-Naveed/StorageManagementService) — Nida Naveed
- [Account management](https://github.com/NavairaRehman/UserAccMgmtServ) — Navaira Rehman

The [submodule configuration](.gitmodules) lists the component repositories. Running the full gallery requires access to those services and their configuration. For the offline checks, use the current usage-monitoring repository. The gallery’s pinned revision predates the test script.
