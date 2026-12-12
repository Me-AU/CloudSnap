# CloudSnap

CloudSnap is a team photo-gallery project built around separate services for the frontend, controller, storage, accounts, and usage monitoring. This repository brings the components together as Git submodules.

![CloudSnap service architecture](images/architecture.jpg)

| Component | Contributor | Repository |
|---|---|---|
| Usage monitoring | Syed Ahsan Ullah Tanweer | [Usage monitoring](https://github.com/Me-AU/usage-monitoring-microservice) |
| Frontend | Hussain Mehdi Kazmi | [Frontend](https://github.com/Mr-H-Mehdi/FrontendMicroServ) |
| Controller | Shumail Qaiser | [Controller](https://github.com/Shumailseecs21/front-back-service) |
| Storage management | Nida Naveed | [Storage management](https://github.com/Nida-Naveed/StorageManagementService) |
| Account management | Navaira Rehman | [Account management](https://github.com/NavairaRehman/UserAccMgmtServ) |

I implemented the usage-monitoring service. It records per-user bandwidth in MongoDB and exposes a separate email-alert route. The service acknowledges the alert request when it initiates the mail attempt. Confirm delivery through the mail transport.

The [submodule configuration](.gitmodules) records the linked services and their branches. Service access and configuration are needed to run the team project end to end.
