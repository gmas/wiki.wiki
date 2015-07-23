### add SSH key to Dokku
```shell
cat ~/.ssh/id_rsa.pub| ssh ubuntu@acceptance.twigtale.com "sudo sshcommand acl-add dokku [description]"
```
