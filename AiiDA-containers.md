This is a list of containers / virtual machine setups related to AiiDA and the AiiDA lab

### Docker containers
 * [aiidateam/aiida-prerequisites](https://github.com/aiidateam/aiida-prerequisites): container with prerequisites for running AiiDA, including postgresql, rabbitmq and python
 * [aiidateam/aiida-core](https://github.com/aiidateam/aiida-core/blob/develop/Dockerfile): container with latest aiida-core version ready to use. Starts `FROM aiidateam/aiida-prerequisites`
 * [aiidateam/aiidalab-docker-stack](https://github.com/aiidalab/aiidalab-docker-stack): AiiDA lab container. Used in the [production AiiDA labs](http://materialscloud.org/aiidalab), but can also be used locally. Starts `FROM aiidateam/aiida-core`

 * [aiidateam/aiida-restapi-container](https://github.com/aiidateam/aiida-restapi-container): Container for serving a REST API for an AiiDA profile using an external Postgres server and file repository. Does not start from aiida-core, since postgres/rabbitmq are not needed
 * [aiidateam/aiida-optimade](https://github.com/aiidateam/aiida-optimade): Container for running an OPTIMADE 
 API for an AiiDA profile. Similar to REST API container.

### Ansible roles
 * [marvel-nccr.aiida](https://github.com/marvel-nccr/ansible-role-aiida): Sets up AiiDA on Ubuntu, CentOS and Fedora
 * [marvel-nccr.aiidalab](https://github.com/marvel-nccr/ansible-role-aiidalab): Installs `aiidalab` python package to use as a *user* (for Quantum Mobile VM)
 * [marvel-nccr.aiidalab-server](https://github.com/aiidalab/ansible-role-aiidalab-server): Install AiiDA lab multi-user server using Docker (here is a [playbook using it](https://github.com/aiidalab/ansible-playbook-aiidalab-server))

### kubernetes
 * [aiidalab-k8s](https://github.com/aiidalab/aiidalab-k8s): kubernetes scripts for deploying AiiDA lab on kubernetes