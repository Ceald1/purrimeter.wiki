Welcome to the purrimeter wiki!

with the power of microservices it's possible to make a scalable EDR and SIEM that's fault tolerant using this framework!

Here's a  basic overview of the architecture:
![Alt text](./static/architecture_v2.drawio.svg)



Database architecture/namespaces for enrichments and alerts:
![Alt text](./static/database.drawio.svg)

## Notes:
* Alerts can scale horizontally with clustering. There's a pre-made docker compose that does this in the parent purrimeter repository