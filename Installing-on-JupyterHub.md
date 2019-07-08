# Initial setup


## Installation


### Check prerequisites

- A Linux/Unix based system
- [Python](https://www.python.org/downloads/) 3.5 or greater
- [nodejs/npm](https://www.npmjs.com/)

  * If you are using **`conda`**, the nodejs and npm dependencies will be installed for
    you by conda.

  * If you are using **`pip`**, install a recent version of
    [nodejs/npm](https://docs.npmjs.com/getting-started/installing-node).
    For example, install it on Linux (Debian/Ubuntu) using:

    ```
    sudo apt-get install npm nodejs-legacy
    ```

    The `nodejs-legacy` package installs the `node` executable and is currently
    required for npm to work on Debian/Ubuntu.

- TLS certificate and key for HTTPS communication
- Domain name

### Install packages

#### Using `conda`

To install JupyterHub along with its dependencies including nodejs/npm:

```bash
conda install -c conda-forge jupyterhub
```

If you plan to run notebook servers locally, install the Jupyter notebook
or JupyterLab:

```bash
conda install notebook
conda install jupyterlab
```

#### Using `pip`

JupyterHub can be installed with `pip`, and the proxy with `npm`:

```bash
npm install -g configurable-http-proxy
python3 -m pip install jupyterhub    
```

If you plan to run notebook servers locally, you will need to install the
[Jupyter notebook](https://jupyter.readthedocs.io/en/latest/install.html)
package:

    python3 -m pip install --upgrade notebook

### Run the Hub server

To start the Hub server, run the command:

    jupyterhub

Visit `https://localhost:8000` in your browser, and sign in with your unix
PAM credentials.

*Note*: To allow multiple users to sign into the server, you will need to
run the `jupyterhub` command as a *privileged user*, such as root.
The [wiki](https://github.com/jupyterhub/jupyterhub/wiki/Using-sudo-to-run-JupyterHub-without-root-privileges)
describes how to run the server as a *less privileged user*, which requires
more configuration of the system.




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
