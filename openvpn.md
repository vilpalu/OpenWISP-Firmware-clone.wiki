## Creating OpenVPN certs for openwisp-fw

creat variables:
'. ./vars'
'./build-key --batch dev_name' dev_name is usefull for revoking certs at server.
This script creats dev_name.crt and dev_name.key files. For openwisp-fw you must rename these files to
dev_name.crt to client.crt and dev_name.key to ta.key . Also you need copy server cert and rename to ca.crt. 