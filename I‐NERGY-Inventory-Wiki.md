This is the Wiki page for the **I-NERGY Inventory** application. An analytical description of all the available pages is provided, along with representative screenshots of the actual implementation.

The **I-NERGY Inventory** runs in [https://inventory.inergy.epu.ntua.gr/](https://inventory.inergy.epu.ntua.gr/).

This application serves as the central hub for all I-NERGY Services, featuring dedicated pages for each service, complete with all the necessary information and documentation.

A more detailed description follows.

# User Interface

## Homepage

The Homepage features five separate components, each one dedicated to one of the five different service categories of I-NERGY.
These categories are **'ΑΙ for Energy Networks (I-NET)'**, **'AI for Distributed Energy Resources (I-DER)'**, **'AI - Other Energy Efficiency & Non-Energy Domains (I-ENEF)'**, **'General Analytic Tools'** and **'Tools for ML Pipeline'** and, when expanded, separate cards presenting each service appear.

![image](https://github.com/I-NERGY/inergy_inventory/assets/42711392/5b727a9a-9cd0-4f7a-acf3-509159a2418e)

## Service page

In this page, each service is thoroughly presented. A lot of fields, like short description, full description, repository links, service links, demo video links are displayed, as well as a representative image and a screenshot gallery which allows users to navigate through the images.

![image](https://github.com/I-NERGY/inergy_inventory/assets/42711392/8ef5f629-6c65-4ef6-8ef3-e7019526fc5b)

![image](https://github.com/I-NERGY/inergy_inventory/assets/42711392/48158887-4e37-49cc-ba3b-0f471ef92127)

# Additional Features

## Security Framework integration

As mentioned above, this front-end application is fully integrated with **I-NERGY's Security Framework**, which is based on **Keycloak**, an open-source identity and access management solution. This integration allows denying access to the dashboard for non-logged-in users.

## Search functionality

A search component is included in the dashboard, allowing users to search for services, based on their name or their category.
![image](https://github.com/I-NERGY/inergy_inventory/assets/42711392/ac5866a2-9477-4f63-8623-fa45143596f5)

![image](https://github.com/I-NERGY/inergy_inventory/assets/42711392/a702f70e-ada7-43ea-bb9b-79aebeae8799)



# Deployment Instructions
For deployment instructions, please refer to the **README.md** file available at this link: [GitHub - I-NERGY/inergy_inventory](https://github.com/I-NERGY/inergy_inventory).


