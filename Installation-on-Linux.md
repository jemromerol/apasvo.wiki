###Option 1: Prebuilt packages (Recommended)

Prebuilt distributions are the recommended installation method because they don't require installing any extra software. Just download the appropriate package for your architecture, unzip its contents into the directory of your choice and you can start using the application.

Prebuilt packages of APASVO for Linux are available for both 32-bit and 64-bit architectures. You can download them [here](https://github.com/jemromerol/apasvo/releases).

>**Warning**
>
>Prebuilt packages for Linux require GLIBC version 2.13 or newer to work. You can check your GLIBC version >with:
>
>```bash
>$ ldd --version
>```

###Option 2: Installation from Pypi


>**Warning**
>
>Installing from PyPI is a long and delicate process that involves installing several large libraries and their dependencies, so it is discouraged unless you are confident about installing python applications with multiple dependencies from source. In any case, **PREBUILT PACKAGES ARE THE RECOMMENDED WAY OF INSTALLING APASVO**.

####<a name="prerequisites"></a>Prerequisites
Make sure you have Python 2.7.x installed. Then, install the latest [pip](http://pip.readthedocs.org/en/latest/installing.html) distribution.

####<a name="dependencies"></a>Installation of required dependencies
APASVO depends on a list of Python packages, which you can check in the project's [requirements.txt](https://github.com/jemromerol/apasvo/blob/develop/requirements.txt) file. These packages are automatically installed when APASVO is installed from Python repositories by using pip or from source code via [setuptools](https://pythonhosted.org/an_example_pypi_project/setuptools.html#using-setup-py).

However, some of these packages require installation of a number of additional dependencies. If you're on a Debian / Ubuntu system, you can install these dependencies using the command:

```bash
$ sudo apt-get build-dep python-pyside python-matplotlib python-numpy python-scipy libxml2-dev libxslt-dev python-dev
```

Or if you are in Fedora/RedHat, first install `yum-builddep` and then use the command:

```bash
$ su -c "yum-builddep python-pyside python-matplotlib libxml2-dev libxslt-dev python-dev"
```

####Install
You can install the latest version of APASVO from Python repositories by using the command:

```bash
$ pip install --use-wheel apasvo
```


###Option 3: Installation from source

First, make sure you meet the requirements explained in [Prerequisites](#prerequisites) and install the needed dependencies as explained in [Installation of required dependencies](#dependencies) section.

Then, download the latest version from [GitHub repository](https://github.com/jemromerol/apasvo). If you have git installed, you can use the following command:

```bash
$ git clone https://github.com/jemromerol/apasvo.git
```

Finally, enter the newly created directory containing the source code and run:

```bash
$ python setup.py install
```