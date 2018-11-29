Tendrl supports etcd’s TLS-based security model which supports authentication and encryption of traffic between etcd and tendrl components.

By default, etcd functions without authentication and encryption but it is recommended to use TLS authentication for client-server encryption.

### Prerequisites
The tendrl-ansible installation does not generate and deploy encryption certificates and keys. To configure etcd TLS client-server authentication, generate and deploy encryption certificates on all the nodes of the cluster before executing tendrl-ansible.

Before setting up the Transport Layer Security (TLS ) encryption, ensure the following encryption component is generated:

### Private Keys
Generate a private key and a client certificate for each storage node and the tendrl server. For more information, see the [Generating self-signed certificates](https://coreos.com/os/docs/latest/generate-self-signed-certificates.html).
