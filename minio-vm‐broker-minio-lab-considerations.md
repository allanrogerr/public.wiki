Considerations for running labs on datacenter

1.- Consider usable higher port numbers from https://github.com/allanrogerr/minio-lab-terraform/blob/main/ansible/roles/haproxy/templates/haproxy-datacenter.cfg.j2

2.- The following port ranges are usable:
https: 443, 9000..9099, 30000..30099
http: 80, 10000..10099, 31000..31099
ssh: 20000..20099

Note: As seen above, nodeports for k8s on http/s can be taken from the range 30000..30099, 31000..31099



Issue: podman-compose does not respect the networks directive
This means that for example in the IAM lab, the ldap server in its docker container will not be able to communicate with the minio server process running on its respective container.
Solution: use the host LXC container ip address to communicate between the ldap server and the minio server. TO do this:
1.- change `components."org.keycloak.storage.UserStorageProvider".config.connectionUrl` ip address to the LXC host private IP address obtained by the following command: 
	`echo $(ip -4 addr show eth0 | grep -oP '(?<=inet\s)\d+(\.\d+){3}')`
2.- use the same LXC host private IP address in the `server_addr` parameter of the `mc idp ldap add` command