Step -1 
Create inventory.ini, and check ping is it connect to server or not
[ec2]
13.201.28.226 ansible_user=ubuntu ansible_ssh_private_key_file=/home/ubuntu/abc.pem
Check ping → 
'''
ansible -i inventory.ini ec2 -m ping
'''

Step -2 
Create multi playbooks.yml files and deploy website using nginx
\__main.yml
     \__Playbooks/
                \__env.yml
                \__app.yml
                \__deploy.yml

''' 
sudo ansible-playbook -i inventory.ini main.yml
'''
