[Ansible][ansible] playbook to configure my (private) Minecraft server. The
philosophy here is that everything should be configured _here_ and deployed
over Ansible. Any manual changes to the server configuration will likely be
overwritten.

Installed components
====================

* [Paper][paper] server
* Systemd service
* [mcrcon][mcrcon] to interact with the console
* Daily server backups - not enabled
* Lighttpd server (with SSL) for access to BlueMap

Plugins
=======
* [Vault][vault]
* [EssentialsX][esx] (With Anti-Build)
* [BlueMap][bluemap]
* [LuckPerms][lp]
* [DeadChest][deadchest]
* [Multiverse][mv] (Core, Portals, Inventories)


Prereqs
=======
* Ubuntu 26.04
* A user capable of sudoing
* Pipenv (for Python dependencies) on your workstation - `pip install pipenv`

Setup
=====
1. Clone this repository
2. Get the vault password and put it in a file named `vault-password`. You can,
   of course, start from scratch. All "secret" variables are proxied in
   their roles (look for references to vars that begin with `vault_`).
3. Install the required Python packages
    ```bash
    pipenv install
    ```

Configuration
=============
* `production` - Server inventory
* `group_vars/servers/vars.yml` - Global configuration values
* `group_vars/servers/vault.yml` - Secret configuration values
* `main.yml` - the list of roles applied to the servers by default
* `/roles` - the actual Ansible roles

Use
=====

```bash
$ ansible-playbook main.yml --user <remote_user>
```

[ansible]: https://www.ansible.com/
[bluemap]: https://bluemap.bluecolored.de/
[esx]: https://www.spigotmc.org/resources/essentialsx.9089/
[lp]: https://luckperms.net/
[mcrcon]: https://github.com/Tiiffi/mcrcon
[paper]: https://papermc.io/
[vault]: https://www.spigotmc.org/resources/vault.34315/
[deadchest]: https://dev.bukkit.org/projects/dead-chest
[mv]: https://www.spigotmc.org/resources/multiverse-core.390/
