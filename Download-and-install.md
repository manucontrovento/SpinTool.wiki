# Download and install

## Download

Get the last Source Code version on GitHub: https://github.com/manucontrovento/superboucle

Or get latest release from https://github.com/manucontrovento/superboucle/releases

### Requirements

* Python 3
* Pip for python 3
* Python modules : Cffi, PySoundFile, Numpy, PyQT 5
* Running jack server 

Recommended:

* a2jmidid to access midi controller 
* Carla to save connections 

## Installation

Install Jack server: 

* **sudo aptitude install jackd2 qjackctl**

Install midi bridge (optional):
 
* **sudo aptitude install a2jmidid**

Install python modules: 

* **sudo aptitude install python3 python3-pip python3-cffi python3-numpy python3-pyqt5**

* **sudo pip3 install PySoundFile**

Download SuperBoucle and extract it to your preferred directory. 

## Running

Start Jack audio server and then run SuperBoucle.sh script from SuperBoucle directory:

**./SuperBoucle.sh**