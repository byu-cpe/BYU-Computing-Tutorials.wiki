The python language comes with Linux and your particular Linux kernel will depend on a particular version being present.  So, you don't want to just replace what it came with.  

The proper way to have multiple version that can coexist is to use update-alternatives.  

Assume you have 3 versions of python installed.  

Now, run these commands (just once):
``` 
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.6 1
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.7 2
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.8 3
 ```
The last argument is the priority.  In this case python3.8 has priority 3, so it has the highest priority. 
 
You can then run
``` 
sudo update-alternatives --config python3
```
to pick what version of python3 to use in your system.  By default it will be on (auto) mode where it picks the highest priority.  But you can switch and then switch back later if you need to.
