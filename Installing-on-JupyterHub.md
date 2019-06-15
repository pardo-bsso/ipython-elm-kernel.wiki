# Initial setup

This is a brief summary of how to test this kernel on AWS.

* First follow the instructions at [http://tljh.jupyter.org/en/latest/install/amazon.html](http://tljh.jupyter.org/en/latest/install/amazon.html) to install JupyterHub in an AWS instance.

* Log in as admin and start a new _Terminal_ session. Run this command:

```bash
sudo -E pip install git+https://github.com/pardo-bsso/ipython-elm-kernel.git@master#egg=elm_kernel
```

* Refresh the Jupyter page on the browser, you should see the Elm kernel in the list.


# Creating filters

See [https://github.com/pardo-bsso/ipython-elm-kernel/blob/devel/README.md](https://github.com/pardo-bsso/ipython-elm-kernel/blob/devel/README.md) for a general description of how to write a filter/logger and [https://github.com/pardo-bsso/ipython-elm-kernel/blob/devel/examples/ipython_kernel_elm_config.py](https://github.com/pardo-bsso/ipython-elm-kernel/blob/devel/examples/ipython_kernel_elm_config.py) for a sample.

Filters that apply to _all_ the users should be in */etc/ipython/ipython_kernel_elm_config.py*

Filters for a specific user should be in */home/USERNAME/.ipython/profile_default/ipython_kernel_elm_config.py*


# Disabling the default Python 3 kernel

If you wish to disable the default kernel and replace it with Elm create or edit the file */etc/jupyter/jupyter_notebook_config.py* and add the following content:

```python
c.KernelSpecManager.ensure_native_kernel = False
c.KernelSpecManager.whitelist = {'elm',}
c.MultiKernelManager.default_kernel_name = 'elm'
```

After reloading the notebook you should only see Elm as a kernel.
