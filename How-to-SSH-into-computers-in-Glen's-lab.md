# General setup

Currently, the computers are hooked up to a network managed by DIRO. We are unable to directly port forward them, or setup our own login node at the moment. This might change in the future.

To access the machines, we must first SSH into DIRO's login node. We then SSH into our machines from there.

# Setting up the login node

Follow the instructions [here](https://support.iro.umontreal.ca/doku.php?id=modifier_mdp) to get a username and password for the arcade.iro.montreal.ca login node.

Unfortunately, this login node uses Kerberos as its login manager, which makes public key authentication unusable. At the time, we are stuck with password-based authentication. There are some workarounds that streamline this, but it seems they still require human interaction with the terminal. This [help page](https://support.iro.umontreal.ca/doku.php?id=ssh) proposes setting up [SSH multiplexing](https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Multiplexing) to merge SSH sessions and make them persist some amount of time after termination. This is a weird solution, but it does remove some friction.

# Setting up the lab machine

If you don't already have an account on the machine you want to connect to, you'll have to arrange a way to create one. You can reach out to Simon or someone else you know already has an account.

For your own convenience and for security reasons, we ask that you setup public key authentication. **Password authentication should only be enabled momentarily to setup your encryption key.**

# Making a convenient SSH config

Having aliases that directly connect you to the lab machines is convenient, and often needed for many use cases (for example, when using the Visual Studio Code SSH extension). The `ProxyJump` attribute can be used to set this up. Below is an example configuration that allows directly accessing the `green` and `blue` lab machines:

```
Host arcade
   HostName arcade.iro.umontreal.ca
   User <<your DIRO username here>>
   PreferredAuthentications password

Host blue
   ProxyJump arcade
   HostName 172.19.8.33
   User <<your lab username here>>
   PreferredAuthentications publickey

Host green
   ProxyJump arcade
   HostName 172.19.8.32
   User <<your lab username here>>
   PreferredAuthentications publickey
```

The SSH multiplexing workaround can be implemented like this (this assumes `~/.shh/control` exists; you will need to create it):

```
Host arcade
   HostName arcade.iro.umontreal.ca
   User <<your DIRO username here>>
   PreferredAuthentications password
   ControlPath ~/.ssh/control/%r@%h:%p
   ControlMaster auto
   ControlPersist 60m
```

The session persistance time can be adjusted as you wish by changing the value associated with the `ControlPersist` attribute.