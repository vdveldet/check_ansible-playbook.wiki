Welcome to the check_ansible-playbook wiki!

Installation
Copy the check_ansible-playbook to your plugin directory and make it executable

cp /usr/lib64/nagios/plugins/check_ansible-playbook
chmod +x /usr/lib64/nagios/plugins/check_ansible-playbook

Setup Sudo to allow icinga to execute this a ansible user (in the example this is root)
Ex: Add the lines below in the file /etc/sudoers.d/check_ansible-playbook

Defaults:icinga !requiretty
icinga ALL=(ALL) NOPASSWD: /usr/lib64/nagios/plugins/check_ansible-playbook

Setup Icinga to use the service
Define a new template and check interval

template Service "ansible-service" {
  max_check_attempts = 5
  check_interval = 1h
  retry_interval = 30s
}

Define a service that will execute this play-book

apply Service "ansible-playbook" {
  import "ansible-service"

  check_command = "ansible-playbook"
  assign where host.vars.ansible == "1"
}

Define the checkcommand
object CheckCommand "ansible-playbook" {
        import "plugin-check-command"

        command = [ "/usr/bin/sudo",  PluginDir + "/check_ansible-playbook" ]
	
	arguments = {
                        "--playdir" = {
                          value = "/home/ansible/"
                          description = "Directory containing the playbook and ansible configuration"
                          required = true
                        }
                        "--play-book" = {
                          value = "compliance.yml"
                          description = "Playbook to execute"
                          required = true
                        }
			"--hostfile" = {
                          value = "hosts"
                          description = "hostfile to use"
                          required = true
                        }
        }
For the ansible host set the variable to 1 and the playbook will be executed.

}

