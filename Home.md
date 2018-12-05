Welcome to the STP wiki!
### How to make dhcp service
change dictionary to Auto_Install
```
./install_dhcp.sh ethX 192.168.4.2
```

paramiko.

need remove the python-gssapi
```
rpm -qa | grep gssapi
yum remove python-gssapi-1.2.0-3.el7.x86_64

pip install paramiko
pip install pyserial
pip install suds
```
### Flexflow program
```
#!/usr/bin/env python
# coding: utf-8

from suds.client import Client
from suds.xsd.doctor import ImportDoctor,Import
def getStationName():
    url = "http://www.webxml.com.cn/WebServices/TrainTimeWebService.asmx?wsdl"
    imp = Import('http://www.w3.org/2001/XMLSchema',
                 location='http://www.w3.org/2001/XMLSchema.xsd')
    imp.filter.add("http://WebXml.com.cn/")
    doctor=ImportDoctor(imp)
    test = Client(url,doctor=doctor)
    print test.service.getStationName()
def FFGetInfo():
    url = "http://10.104.39.19/FFTesterJAX/FFTester20.asmx?WSDL"
    test = Client(url)
    print test.service.Hello("fff","ba")

def getWeither():
    imp = Import('http://www.w3.org/2001/XMLSchema',
                 location='http://www.w3.org/2001/XMLSchema.xsd')
    imp.filter.add('http://WebXml.com.cn/')
    doctor = ImportDoctor(imp)
    test = Client('http://www.webxml.com.cn/WebServices/WeatherWebService.asmx?wsdl', doctor=doctor)
    #test = Client('http://www.webxml.com.cn/WebServices/WeatherWebService.asmx?wsdl')
    #print test.service.getStationName()
    print test.service.getWeatherbyCityName(u'上海')


if __name__=="__main__":
    #FFGetInfo()
    getWeither()

```
