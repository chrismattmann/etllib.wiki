This document is a step by step to installation of etllib:

### **Installation Steps in Ubuntu: **
```
1. Install JCC (sudo apt-get install jcc)  *set variable JCC_JDK to your Java home*
2. git clone https://github.com/chrismattmann/tika-python.git
3. cd tika-python
4. sudo python setup.py build
5. sudo python setup.py install
```
Open console and type the following to commands to check installation of tika-python:
```
$ python
.
.
>> import tika
>>
```
If the you do not get any messages after `import tika` then installation is successful. We are ready to move forward with the etllib installation:

```
1. git clone https://github.com/chrismattmann/etllib.git
2. cd etllib
3. pip install -e .[Tika]
```

Check installation by opening the console and writing the following:

```
$ python
.
.
>> import etl
>>
```

If the you do not get any messages after `import etl` then instalation is  success.