= Easier Access to the servers =
It is very strongly recommended that you make sure you remember your password (it is very easily forgotten when not used regularly).  

----

First setup a proxy in your ssh configuration files:  

    ~/.ssh/config  

You can just create it if it is not already there. In this file you can set
up aliases that will forward you directly to the servers:

# Setup direct access to remote-servers
In your config file add:  
<syntaxhighlight lang="bash">
Host <name> <remote-server>

ProxyCommand ssh -q <proxy-server> "nc -w 1 %h %p"
</syntaxhighlight>
  
It is also possible to add a similar ProxyCommmand to ssh directly to  
<syntaxhighlight lang="bash">
Host  <name> <remote-server>
     Hostname <remote-server>
     ProxyCommand ssh -q <proxy-server> nc -q0 <remote-server> 22
</syntaxhighlight>

After adding this to your configuration, you can ssh directly to the servers
mentioned under Host, and it will automatically ssh through the <proxy-server> 
to these hosts. This also works with scp. So, for instance it is possible to:

    scp <name>:path/filename .

In addition, you can specify that ssh connections should always use X-forwarding,
and to compress all data:
<syntaxhighlight lang="bash">

Host *
Compression yes
ForwardX11 yes
</syntaxhighlight>  


Finally, working with the servers can be greatly simplified if
you set up an ssh-agent so that you only have to log in once, and that the password
will then be remembered for the entire session. There are many sites on the internet
explaining how to do this. It is particularly easy to set up on Macs, where ssh-agent
is always running by default - on Linux and Windows, you might have to set a few
additional things up. Here is a page describing how to set it up:
    http://mah.everybody.org/docs/ssh

