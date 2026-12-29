# Learn Ansible

Just learning **Ansible**. Nothing much important is here.

## Steps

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
