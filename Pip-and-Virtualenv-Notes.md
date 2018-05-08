### Understanding Pip and Virtualenv and the $PATH variable

When you run `virtualenv ~/my_virtual_env` you get a new folder, and in this folder you can see that inside `~/my_virtual_env/bin` there is a `python` symlink to the system python, but `~/my_virtual_env/lib` will be a directory to install your own versions of python packages. 

This will only work while your are “inside” your virtual env, as in, after you've done `source ~/my_virtual_env/bin/activate`. 

This really just adds and entry to your `$PATH` variable which makes this new python symlink the default, as well as the `pip` binary alongside of it.

Otherwise, when not inside this virtual environment, you can see that the $PATH variable will not have this entry for `~/my_virtual_env/bin`, so the system python for `/opt/common/CentOS_6-dev/python/python-2.7.10/bin` will be used.