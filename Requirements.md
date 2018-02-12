# Prepare your testing environment

* IBM Supported ‘mode’ using RedHat enterprise Linux
  * Suggestion for tester/developers, get a [RedHat Developer account](http://developer.redhat.com)
  * [Instruction for adding Docker to RHEL 7.4](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux_atomic_host/7/html-single/getting_started_with_containers/#getting_docker_in_rhel_7)
* Unsupported ‘mode’ using Centos 7

* [Domino system requirements](https://www-01.ibm.com/support/docview.wss?uid=swg27039945)<br>
* [IBM Technote regarding Domino support in Docker](http://www-01.ibm.com/support/docview.wss?uid=swg22013200)

# Domino software packages needed for building your images

Domino installers cannot be distributed. Bring your own.

Target packages are:

* IBM Domino 9.0.1 Intel Linux 64 bits (CIQ7ZEN - DOMINO_9.0.1_64_BIT_LIN_XS_EN.tar)
* IBM Domino 9.0.1 FP10 Intel Linux 64 bits (CNQ2HEN: domino901FP10_linux64_x86.tar)
* IBM Domino 9.0.1 FP9 Templates (CNL9DEN - ND_901FP9_EN_templates.zip)

**Note:** _Social Edition components are not going to be part of the Docker Image_