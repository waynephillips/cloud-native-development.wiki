[dev-release-badge]:https://dow-vsts.vsrm.visualstudio.com/_apis/public/Release/badge/df81077a-e0e1-468b-b464-26f512c88e0b/111/176
[test-release-badge]:https://dow-vsts.vsrm.visualstudio.com/_apis/public/Release/badge/df81077a-e0e1-468b-b464-26f512c88e0b/111/176
[prod-release-badge]:https://dow-vsts.vsrm.visualstudio.com/_apis/public/Release/badge/df81077a-e0e1-468b-b464-26f512c88e0b/111/176
[build-status-image]:https://dow-vsts.visualstudio.com/Market%20Sell/_apis/build/status/sample-service-portal%20CI
[build-status-link]:https://dow-vsts.visualstudio.com/Market%20Sell/_apis/build/status/sample-service-portal%20CI?branchName=master
# Name
- Name of the Project

# Project status
- Is Project active, on hold, retired?

## Environments:

<!-- Replace the links below with your actual environment links & then delete this comment -->

| Environment | Resource Group | Deployment Status |
| --- | --- | --- |
| [Dev : newappd](https://dow.com) | [RG-NewApp-DV-01](https://dow.com) | ![dev-release-badge] |
| [Test : newappt](https://dow.com) | [RG-NewApp-NP-01](https://dow.com) | ![test-release-badge] |
| [Prod : newapp](https://dow.com) | [RG-NewApp-PD-01](https://dow.com) | ![prod-release-badge] |


# Description
- Let people know what your project can do specifically. Provide context and add a link to any reference visitors might be unfamiliar with. A list of Features or a Background subsection can also be added here. If there are alternatives to your project, this is a good place to list differentiating factors.
- State its goals/what problem(s) it solves.
- Note and briefly describe any key concepts (technical, philosophical, or both) important to the user’s understanding.
- If possible, include screenshots or demo videos.

# Getting Started
## Technologies used
## Setup/Installation 
(list specific steps)

# Architecture
## System Context Diagram
- show the diagram and link the the architecture canvas PPT file
## Container Diagram
- The Container diagram shows the high-level shape of the software architecture and how responsibilities are distributed across it. It also shows the major technology choices and how the containers communicate with one another.
## Component Diagram
- Next you can zoom in to each container further to visualize the major structural building blocks and their interactions. The Component diagram shows how a container is made up of a number of components, what each of those components are, their responsibilities and the technology/implementation details. If your components don’t all fit on a single diagram, create multiple versions showing different portions of the container.
## Code (optional)
- Finally, if you really want or need to, you can zoom into an individual component to show how that component is implemented. This is an optional level of detail and is often available on-demand from tooling such as IDEs. Ideally this diagram would be automatically generated using tooling (e.g. an IDE or UML modeling tool), and you should consider showing only those attributes and methods that allow you to tell the story that you want to tell. This level of detail is not recommended for anything but the most important or complex components.
## Deployment Diagram
- A deployment diagram allows you to illustrate how containers in the static model are mapped to Dow’s infrastructure/cloud environments. This deployment diagram is based upon Dow’s standard cloud deployment diagram, although simplified slightly to show the mapping between containers and deployment nodes. A deployment node is something like physical infrastructure (e.g. a physical server or device), virtualized infrastructure (e.g. IaaS, PaaS, a virtual machine), containerized infrastructure (e.g. a Kubernetes container/cluster), an execution environment (e.g. a database server, Azure PaaS), etc.

# Roadmap
- If you have ideas for releases in the future, it is a good idea to list them in the README.

# Authors and Acknowlegement
- Show your appreciation to those who have contributed to the project.

# Support
- Tell people where they can go to for help. It can be any combination of an issue tracker, a chat room, an email address, etc.



