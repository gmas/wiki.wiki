#### Run with python2.7
`ansible-playbook -e "ansible_python_interpreter=/usr/bin/python2.7"  -v ./helloworld.yml`

#### Execute arbitrary command on hosts using dynamic inventory
`ansible tag_Name_prometheus_server -i ec2.py --vault-password-file=~/.vault-pass-file -m shell -a "cat /etc/cloudwatch-exporter/config.yml"`