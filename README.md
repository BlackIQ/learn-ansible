# Learn Ansible

Just learning **Ansible**. Nothing much important is here.

## Steps

Whatever I learn, I write here!

### 1. How to ping and test connections?

Using `ansible all`:

```shell
ansible all -i inventory -m ping
```

The `-m` means module. `-i` means the inventory file.

Now we used the ping module. It's Ansible ping. Not ICMP.

You can use `--key-file` and specify the path of your ssh key.

The output:

```shell
➜  learn_ansible git:(main) ansible all -i inventory -m ping
root@10.1.99.236 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false,
    "ping": "pong"
}
root@10.1.99.235 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false,
    "ping": "pong"
}
root@10.1.99.234 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3.12"
    },
    "changed": false,
    "ping": "pong"
}
```

### 2. The Ansible Config

You can make a file `ansible.cfg` like this:

```cfg
[defaults]
inventory = inventory
```

It means the inventory is the inventory file. You may name it hosts or whatever. Just change it to `inventory = the_file`.

So, then we can make our commands shorter.

```shell
ansible all -m ping
```

As you can see, we didn't specify the inventory file.

### 3. List of hosts

To see list of hosts, just run:

```shell
ansible all --list-hosts
```

And you get:

```shell
➜  learn_ansible git:(main) ✗ ansible all --list-hosts
  hosts (3):
    root@10.1.99.236
    root@10.1.99.235
    root@10.1.99.234
```

### 4. Gather Facts

You can get information about hosts easily using `gather_facts` module. How?

```shell
ansible all -m gather_facts
```

The out output is so long and let's limit the hosts to 1:

```shell
ansible all -m gather_facts --limit root@10.1.99.234
```

The limit just do the job on one host.

### 5. Privilages

For example you can run a command like `apt` but it needs **sudo** privilage.

```shell
ansible all -m apt
```

How to give privilage?

```shell
ansible all -m apt --become --ask-become-pass
```

For example let's update our packages with `-a`:

```shell
ansible all -m apt -a update_cache=true --become --ask-become-pass
```

The `update_cache` is an arg for module `apt`.

### 6. Install a package for every host

As we are using `apt` so let's install something

```shell
ansible all -m apt -a name=tree --become --ask-become-pass
```

Here we installed `tree` for every host!

### 7. Multi args

We can have many args. Just put them in " ". Example:

```shell
ansible all -m apt -a "name=tree state=latest" --become --ask-become-pass
```

### 8. Upgrade servers!

Just use `upgrade` arg!

```shell
ansible all -m apt -a upgrade=dist --become --ask-become-pass
```

### 9. How ro play books?

I made a file `install_zip.yml` and defined only install zip package.

```shell
ansible-playbook --ask-become-pass install_zip.yml
```

And the output is like this:

```shell
PLAY [all] *******************************************************************************************************************************************************************************************

TASK [Gathering Facts] *******************************************************************************************************************************************************************************
ok: [root@10.1.99.234]
ok: [root@10.1.99.236]
ok: [root@10.1.99.235]

TASK [install zip package] ***************************************************************************************************************************************************************************
changed: [root@10.1.99.235]
changed: [root@10.1.99.236]
changed: [root@10.1.99.234]

PLAY RECAP *******************************************************************************************************************************************************************************************
root@10.1.99.234           : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
root@10.1.99.235           : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
root@10.1.99.236           : ok=2    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

I made another file `install_tools.yml` and added update repositories and more tasks. This is the output:

```shell
PLAY [all] *******************************************************************************************************************************************************************************************

TASK [Gathering Facts] *******************************************************************************************************************************************************************************
ok: [root@10.1.99.236]
ok: [root@10.1.99.235]
ok: [root@10.1.99.234]

TASK [update repositories] ***************************************************************************************************************************************************************************
changed: [root@10.1.99.234]
changed: [root@10.1.99.235]
changed: [root@10.1.99.236]

TASK [install zip package] ***************************************************************************************************************************************************************************
ok: [root@10.1.99.234]
ok: [root@10.1.99.236]
ok: [root@10.1.99.235]

TASK [install unzip package] *************************************************************************************************************************************************************************
ok: [root@10.1.99.235]
ok: [root@10.1.99.236]
ok: [root@10.1.99.234]

TASK [install rar package] ***************************************************************************************************************************************************************************
ok: [root@10.1.99.235]
ok: [root@10.1.99.236]
ok: [root@10.1.99.234]

TASK [install unrar package] *************************************************************************************************************************************************************************
changed: [root@10.1.99.236]
changed: [root@10.1.99.234]
changed: [root@10.1.99.235]

PLAY RECAP *******************************************************************************************************************************************************************************************
root@10.1.99.234           : ok=6    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
root@10.1.99.235           : ok=6    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
root@10.1.99.236           : ok=6    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

### 9. When!?

Let's work on conditions. If we use 
