O [meTypeset](https://github.com/MartinPaulEve/meTypeset) é um sistema de conversão automática de arquivos OpenOffice em JATS... Criando manual em inglês para eventualmente poder colaborar com o grupo. 

## Basic instalation
Supposing a "nude UBUNTU env", and  supposing *root* user to simplify scripts (if not root, add `sudo` when necessary).

1. The basic packages (libreoffice, python, etc.) 
```sh
# exports only if need (to avoid locale warnings from Perl?)
export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8

sudo add-apt-repository ppa:libreoffice/ppa  # when need most recent versions
apt-get update
sudo apt-get install libreoffice  # there are "server option?"
apt-get install  python
apt-get install  unzip 
apt-get install unoconv 
```
PS: no `apt-get install  basename`... but lets see...

Checks:
```sh
python --version  # Python 2.7.12
unzip --version   # UnZip 6.00
update-java-alternatives -l # java-1.8.0-openjdk-amd64 
```

Now all ready to download and start meTypeset: 
```sh
cd /usr/local/
git clone https://github.com/MartinPaulEve/meTypeset.git
cd meTypeset
```
But if you try `python bin/meTypeset.py`, an "ImportError: No module named lxml" will occur. It is solved by
```sh
apt-get install python-lxml # dependence
#perhaps need also    apt install python-software-properties
```
```
python bin/meTypeset.py docx tests/Sec004.docx /tmp/Sec004
```
working fine!


## Open questions
* OpenJDK is ok for meTypeset? 
* ...

## Complete

to `--debug`  option 
```sh
apt-get install python-pip
pip --version              # pip 8.1.1 from /usr/lib/python2.7/dist-packages (python 2.7)
pip install --upgrade pip  # Successfully installed pip-9.0.1
```

`python bin/meTypeset.py docx tests/cabo/Cecilia2015.docx /tmp/tests/Cecilia  -d > lix`

