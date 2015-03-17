**Problem**: when I start ./yamcs-server.sh it says it cannot resolve host. 

**Solution**: make sure your hostname is written in /etc/hosts. Yamcs uses it to generate name of system parameters (in case there are multiple yamcs servers connected, you know where the parameter is coming from). 
Alternatively you can define in yamcs.yaml the _serverId_ setting:
> serverId: yamcs1
