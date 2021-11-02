We have these actors:

* System Administrator: sets up instances
* Accountant: adds plans, checks payments
* Customer: uses free or paid plans, reserves instances
* User: uses instances. One customer can have multiple users.


The project consists of these parts:

* Django Apps
  * backend: provides UI for the administration and the accounting, used by System Administrator and Accountant
  * frontend: provides UI for the customer
  * api: provides REST API for Python scripts and WordPress plugin (see below)
* Python scripts, command line
  * add new instances to the system, using the REST API of SaasAdmin
  * used by the System Administrator
* WordPress plugin
  * using the REST API of SaasAdmin
  * the website (eg. www.openpetra.com) is a WordPress site
  * this offers self-sign up to customers
  * this offers selection of plans for the customer, and maintaining their payment details


Basic functionality:

* System Administrator adds instances via the command line
* Accountant adds plans in the backend UI
* Customer signs up on the WordPress web page, and starts with the free plan
  * Users get automatically created, and the links to set the initial password are sent to the users.
* Customer can add the payment details, and upgrade the plan.
* The hosted application (instance) checks the current plan, and enables features accordingly
* Accountant creates the SEPA file for Direct Debit of the paid plans.